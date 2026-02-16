# 🚀 OrcaSlicer Development Guide

Complete guide for building, developing, and customizing OrcaSlicer on Ubuntu with Docker.

---

## 📋 Current Build System Overview

OrcaSlicer has a **mature, well-documented build system** with multiple build methods:

### Available Build Methods

1. **Native Linux Build** (`build_linux.sh`)
   - Best for: Active development, iterative changes
   - Speed: Fast rebuilds (1-3 minutes)
   - Output: Binary at `./build/package/bin/orca-slicer`

2. **Docker Build** (`scripts/DockerBuild.sh` + `scripts/Dockerfile`)
   - Best for: Reproducible builds, CI/CD, distribution
   - Speed: 45-60 minutes first build, caches layers
   - Output: Docker image with AppImage inside

3. **Flatpak Build** (`build_flatpak.sh`)
   - Best for: Linux distribution packages
   - Speed: Similar to native
   - Output: Flatpak package

---

## 🏗️ Build System Architecture

### Build Stages

```
┌─────────────────────────────────────────────────────┐
│  Stage 1: System Dependencies (-u flag)             │
│  - Install GTK3, OpenGL, WebKit2, etc.             │
│  - Distribution-specific (Ubuntu/Debian/Arch)      │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│  Stage 2: Build Dependencies (-d flag)              │
│  - Compile deps/ directory (30-45 min)             │
│  - wxWidgets, Boost, OpenVDB, CGAL, etc.           │
│  - Creates ./deps/build/                            │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│  Stage 3: Build OrcaSlicer (-s flag)                │
│  - Compile src/ directory (5-15 min)               │
│  - Links against dependencies                       │
│  - Creates ./build/package/                         │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│  Stage 4: Build AppImage (-i flag) [Optional]       │
│  - Package as portable AppImage (2-5 min)          │
│  - Single executable file for distribution          │
└─────────────────────────────────────────────────────┘
```

---

## 🎯 Quick Start - Your Build Journey

### Option 1: Native Development Build (Recommended for Development)

```bash
# Navigate to project root
cd "/home/bashiri/dev/zib/dev/Work/C and C++/RedSlicer/OrcaSlicer"

# Step 1: Install system dependencies (one-time, requires sudo)
./build_linux.sh -u

# Step 2: Build dependencies (one-time, ~30-45 minutes)
./build_linux.sh -d

# Step 3: Build OrcaSlicer (~5-15 minutes)
./build_linux.sh -s

# Run OrcaSlicer
./build/package/bin/orca-slicer
```

**For Subsequent Builds** (after making changes):
```bash
# Quick rebuild (1-3 minutes)
./build_linux.sh -s

# Clean rebuild if needed
./build_linux.sh -cs
```

### Option 2: Docker Build (For Distribution)

```bash
#Build Docker image with OrcaSlicer inside
./scripts/DockerBuild.sh

# Run OrcaSlicer from Docker
./scripts/DockerRun.sh
```

---

## 🔧 Build Configuration Options

### `build_linux.sh` Flags Reference

```
Essential Flags:
  -u              Install system dependencies (requires sudo, one-time)
  -d              Build dependencies in ./deps/ (one-time)
  -s              Build OrcaSlicer application  
  -i              Build AppImage (portable executable)
  
Build Types:
  -b              Debug build → build-dbg/
  -e              RelWithDebInfo → build-dbginfo/  
  (default)       Release build → build/
  -c              Clean build (removes existing build dir)
  
Performance:
  -1              Single-core build (for low-RAM systems)
  -j N            Use N parallel jobs (default: nproc)
  -r              Skip RAM/disk checks (for <8GB RAM)
  -p              Disable precompiled headers (better ccache)
  
Toolchain:
  -l              Use Clang instead of GCC
  -L              Use lld linker (faster linking)
  -C              Colored compiler output
  
Testing:
  -t              Build tests (requires -s flag)
  
Dry Run:
  -D              Show commands without executing
```

### Common Build Commands

```bash
# First-time complete setup
./build_linux.sh -udsi

# Development workflow
./build_linux.sh -s                    # Quick rebuild
./build_linux.sh -cs                   # Clean rebuild
./build_linux.sh -bs                   # Debug build
./build_linux.sh -st                   # Build with tests

# Performance optimization
./build_linux.sh -j 16 -s              # Use 16 cores
./build_linux.sh -l -L -s              # Clang + lld (faster)
./build_linux.sh -p -s                 # Disable PCH for ccache

# Low-resource systems
./build_linux.sh -1 -r -p -s           # Minimal resource usage
```

---

## 📁 Build Artifacts Locations

After successful build:

```
build/                                  # Main build directory
├── package/
│   ├── bin/
│   │   ├── orca-slicer               # ← Main executable
│   │   └── orca-slicer_profile_validator
│   ├── lib/                           # Shared libraries
│   └── resources/                     # UI resources, profiles
│       ├── images/
│       ├── profiles/                  # Printer/material profiles
│       ├── calib/                     # Calibration objects
│       └── ...
├── tests/                             # Test executables
│   ├── fff_print/
│   ├── libslic3r/
│   └── sla_print/
└── CMakeCache.txt                     # CMake configuration

deps/build/                            # Built dependencies
├── destdir/                           # Installed dependencies
└── ...

# AppImage (if built with -i)
OrcaSlicer_<version>_Linux_<arch>.AppImage  # Portable executable
```

---

## 🐳 Docker Build Details

### Understanding the Docker Build

The `scripts/Dockerfile` uses **Ubuntu 24.04** and follows these steps:

1. **Install system packages** (60+ packages)
   - Build tools: cmake, ninja, gcc/g++
   - GUI libraries: GTK3, WebKit2, OpenGL
   - Media: GStreamer, GLEW
  
2. **Copy project** to `/OrcaSlicer`

3. **Build stages**:
   ```dockerfile
   RUN ./build_linux.sh -u    # Install deps
   RUN ./build_linux.sh -dr   # Build deps, skip RAM check
   RUN ./build_linux.sh -sr   # Build OrcaSlicer
   RUN ./build_linux.sh -ir   # Build AppImage
   ```

4. **User/UID/GID matching** for file permissions

5. **Entrypoint**: `/OrcaSlicer/build/package/bin/orca-slicer`

### Docker Build Commands

```bash
# Build image (reads Dockerfile)
./scripts/DockerBuild.sh

# Build with custom core count
NCORES=8 ./scripts/DockerBuild.sh

# Run GUI application
./scripts/DockerRun.sh

# Run with CLI arguments
./scripts/DockerRun.sh --help
./scripts/DockerRun.sh --slice model.3mf --output model.gcode

# Debug: Access container shell
docker run -it --rm --entrypoint /bin/bash orcaslicer
```

### DockerRun.sh Features

The run script provides:
- ✓ **X11 forwarding** for GUI display
- ✓ **Home directory mounting** for file access
- ✓ **UID/GID matching** for proper permissions
- ✓ **Network access** for printer connectivity
- ✓ **Config persistence** (`~/.config/OrcaSlicer`)

---

## 🧪 Testing Your Build

### 1. Verify Build

```bash
# Check binary exists and runs
./build/package/bin/orca-slicer --version
./build/package/bin/orca-slicer --help

# Test GUI launch
./build/package/bin/orca-slicer &

# Check libraries
ldd ./build/package/bin/orca-slicer | grep "not found"
```

### 2. Run Automated Tests

```bash
# Build tests
./build_linux.sh -st

# Run all tests
cd build && ctest --output-on-failure

# Run specific test suites
./build/tests/libslic3r/libslic3r_tests
./build/tests/fff_print/fff_print_tests
./build/tests/sla_print/sla_print_tests

# Run with filters
./build/tests/libslic3r/libslic3r_tests --list-tests
./build/tests/libslic3r/libslic3r_tests "Polygon*"
```

### 3. Test Slicing Functionality

```bash
# Command-line slicing
./build/package/bin/orca-slicer \
  --load resources/handy_models/testcube.stl \
  --output test.gcode

# Check G-code output
head -n 50 test.gcode
tail -n 20 test.gcode
```

---

## 🔍 Troubleshooting

### Build Issues

#### Out of Memory

**Symptoms**: Build crashes, "killed" message
```bash
# Solution 1: Reduce parallel jobs
./build_linux.sh -j 2 -s

# Solution 2: Use single core
./build_linux.sh -1 -r -s

# Solution 3: Disable PCH
./build_linux.sh -p -1 -r -s
```

#### Missing Dependencies

**Symptoms**: "not found" errors, cmake failures
```bash
# Reinstall system dependencies
./build_linux.sh -u

# Check distribution detection
cat /etc/os-release
```

#### Stale Build Cache

**Symptoms**: Weird linker errors, inconsistent behavior
```bash
# Clean rebuild
./build_linux.sh -cs

# Nuclear option: clean everything
rm -rf build build-dbg build-dbginfo deps/build
./build_linux.sh -ds
```

### Docker Issues

#### Permission Denied

```bash
# Add user to docker group
sudo usermod -aG docker $USER
# Logout and login again

# Or use sudo
sudo ./scripts/DockerBuild.sh
```

#### X11 Display Not Working

```bash
# Allow Docker to access X server
xhost +local:docker

# Run with explicit display
DISPLAY=:0 ./scripts/DockerRun.sh

# Check X display
echo $DISPLAY
```

#### Config Directory Errors

```bash
# Fix permissions
sudo chown -R $USER:$USER ~/.config/OrcaSlicer

# Or create fresh
rm -rf ~/.config/OrcaSlicer
```

### Runtime Issues

#### Missing OpenGL

```bash
# Install mesa drivers
sudo apt install mesa-utils libgl1-mesa-glx libgl1-mesa-dri

# Test OpenGL
glxinfo | grep "OpenGL version"
```

#### SSL Certificate Errors

```bash
# Update certificates
sudo update-ca-certificates

# For Docker, it's already configured with:
# ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
```

---

## 📊 Build Performance Guide

### Expected Build Times

| Task | System | Cores | RAM | Time |
|------|--------|-------|-----|------|
| Install deps (-u) | Ubuntu 24.04 | - | - | 2-5 min |
| Build deps (-d) | Standard | 8 | 16GB | 30-45 min |
| Build OrcaSlicer (-s) | Standard | 8 | 16GB | 5-10 min |
| Build AppImage (-i) | Standard | 4 | 8GB | 2-5 min |
| **Docker full** | Standard | 8 | 16GB | **45-60 min** |
| Incremental rebuild | Standard | 8 | 16GB | 1-3 min |
| Low resource (-1 -r) | Limited | 1 | 4GB | 60-90 min |

### Optimization Tips

```bash
# Use ccache for faster rebuilds
sudo apt install ccache
export PATH="/usr/lib/ccache:$PATH"
./build_linux.sh -p -s  # Disable PCH for better ccache hits

# Use all cores
./build_linux.sh -j $(nproc) -s

# Use Clang + lld for faster linking
./build_linux.sh -l -L -s

# Combine optimizations
./build_linux.sh -j $(nproc) -l -L -p -s
```

---

## 📚 Key Source Files for Customization

### Application Entry Points

```
src/OrcaSlicer.cpp (7,418 lines)
  ├─ CLI argument parsing
  ├─ Error code definitions
  └─ Main slicing logic

src/slic3r/GUI/GUI_App.cpp
  └─ GUI application initialization

src/slic3r/GUI/MainFrame.cpp
  └─ Main window and menu bar
```

### Core Slicing Engine

```
src/libslic3r/
├── Print.cpp/hpp              # Print orchestration
├── GCode.cpp/hpp              # G-code generation
├── PrintConfig.cpp/hpp        # All settings (2,109 lines)
├── PerimeterGenerator.cpp     # Wall generation
└── Fill/                      # Infill patterns
    ├── FillGyroid.cpp
    ├── FillLightning.cpp
    └── [20+ other patterns]
```

### GUI Customization

```
src/slic3r/GUI/
├── Plater.cpp                 # Main 3D view
├── Tab.cpp                    # Settings tabs
├── GUI_Colors.cpp             # Color theming
└── Preferences.cpp            # App preferences
```

### Profiles and Resources

```
resources/
├── profiles/                  # Printer/material profiles
│   ├── BBL/                   # Bambu Lab
│   ├── Prusa/
│   ├── Creality/
│   └── [80+ manufacturers]
├── images/                    # UI icons and images
└── calib/                     # Calibration test objects
```

---

## 🎓 Next Steps for Your Development

### 1. Understand the Architecture

Read these files in order:
```bash
1. CLAUDE.md           # Build commands and architecture
2. AGENTS.md           # Repository guidelines
3. tests/CLAUDE.md     # Testing guide
4. src/libslic3r/PrintConfig.hpp  # All settings
5. src/OrcaSlicer.cpp  # CLI entry point
```

### 2. Make Your First Change

Start with something simple:
```cpp
// Example: Add custom startup message
// File: src/slic3r/GUI/MainFrame.cpp

void MainFrame::init_menubar()
{
    // Add after menu initialization
    wxMessageBox("Welcome to Custom OrcaSlicer!", 
                 "Custom Build", 
                 wxICON_INFORMATION);
}
```

### 3. Build and Test

```bash
# Rebuild with your changes
./build_linux.sh -s

# Test it
./build/package/bin/orca-slicer
```

### 4. Advanced Customizations

See `CUSTOMIZATION_EXAMPLES.md` for:
- Adding custom infill patterns
- Creating new calibration tests
- Modifying UI themes
- Adding printer profiles
- Implementing new G-code features

---

## 🔗 Additional Resources

### Official Documentation
- **Wiki**: https://www.orcaslicer.com/wiki/
- **How to Build**: https://www.orcaslicer.com/wiki/developer-reference/How-to-build.html
- **How to Test**: https://www.orcaslicer.com/wiki/developer-reference/How-to-test.html
- **Calibration Guide**: https://www.orcaslicer.com/wiki/calibration/Calibration.html

### Community
- **Discord**: https://discord.gg/P4VE9UY9gJ
- **GitHub Issues**: https://github.com/OrcaSlicer/OrcaSlicer/issues
- **GitHub Discussions**: https://github.com/OrcaSlicer/OrcaSlicer/discussions

### Code Documentation
- **CLAUDE.md**: Architecture overview
- **AGENTS.md**: Repository guidelines  
- **tests/CLAUDE.md**: Testing guide (961 lines!)
- **SECURITY.md**: Security policy

---

## ✅ Verification Checklist

Before you start developing:

- [ ] Docker installed and running (`docker ps` works)
- [ ] User in docker group or using sudo
- [ ] At least 8GB RAM (16GB recommended)
- [ ] At least 15GB free disk space
- [ ] Git configured for commits
- [ ] Code editor/IDE set up (VS Code, CLion, etc.)
- [ ] Read CLAUDE.md and AGENTS.md
- [ ] Successfully built OrcaSlicer once
- [ ] Verified binary runs (`./build/package/bin/orca-slicer`)

---

**Now you're ready to build and customize OrcaSlicer! 🚀**

For customization examples, see `CUSTOMIZATION_EXAMPLES.md`
