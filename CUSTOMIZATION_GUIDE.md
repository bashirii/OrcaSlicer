# 🎨 OrcaSlicer Customization Guide

Practical examples and workflows for customizing OrcaSlicer to meet your specific needs.

---

## 📋 Table of Contents

1. [Customization Philosophy](#customization-philosophy)
2. [Development Workflow](#development-workflow)
3. [Example Customizations](#example-customizations)
4. [Advanced Topics](#advanced-topics)
5. [Testing Your Changes](#testing-your-changes)
6. [Contributing Back](#contributing-back)

---

## 🎯 Customization Philosophy

OrcaSlicer's architecture supports three levels of customization:

### Level 1: Configuration & Profiles
- **What**: Add/modify printer profiles, materials, processes
- **Files**: `resources/profiles/`
- **Rebuild**: ❌ No rebuild needed
- **Skill Level**: Beginner

### Level 2: Logic & Algorithms
- **What**: Modify slicing algorithms, add features
- **Files**: `src/libslic3r/`
- **Rebuild**: ✅ Required
- **Skill Level**: Intermediate

### Level 3: GUI & User Experience
- **What**: Change UI, add dialogs, modify behavior
- **Files**: `src/slic3r/GUI/`
- **Rebuild**: ✅ Required
- **Skill Level**: Intermediate to Advanced

---

## 🔄 Development Workflow

### Standard Development Cycle

```bash
# 1. Create feature branch
git checkout -b feature/my-custom-feature

# 2. Make changes to source files
vim src/slic3r/GUI/MainFrame.cpp

# 3. Rebuild (quick: 1-3 minutes)
./build_linux.sh -s

# 4. Test your changes
./build/package/bin/orca-slicer

# 5. Run tests if modified core logic
./build_linux.sh -st
cd build && ctest --output-on-failure

# 6. Commit changes
git add .
git commit -m "feat: Add custom feature"

# 7. Repeat 2-6 until satisfied
```

### Iterative Development Tips

```bash
# Keep build window open and rebuild on save
while inotifywait -r -e modify src/; do
    ./build_linux.sh -s && echo "✓ Build successful"
done

# Use debug build for detailed error messages
./build_linux.sh -bs

# Use RelWithDebInfo for debugging with some optimization
./build_linux.sh -es
```

---

## 🎨 Example Customizations

### Example 1: Add Custom Startup Message

**Goal**: Display a custom welcome message when OrcaSlicer starts

**Difficulty**: ⭐ Beginner

**Files to modify**:
- `src/slic3r/GUI/MainFrame.cpp`

**Code changes**:

```cpp
// File: src/slic3r/GUI/MainFrame.cpp
// Find the init_menubar() or init() function

void MainFrame::init_menubar()
{
    // Existing menu initialization code...
    
    // ADD THIS: Custom welcome message
    wxMessageBox(
        wxString::Format(
            "Welcome to Custom OrcaSlicer v%s!\n"
            "Built on: %s %s\n"
            "Custom Build for: Your Company Name",
            SLIC3R_VERSION,
            __DATE__,
            __TIME__
        ),
        "Custom Build",
        wxOK | wxICON_INFORMATION,
        this
    );
}
```

**Rebuild and test**:
```bash
./build_linux.sh -s
./build/package/bin/orca-slicer
```

---

### Example 2: Add Custom Infill Pattern

**Goal**: Create a new "diamond" infill pattern

**Difficulty**: ⭐⭐⭐ Advanced

**Files to create/modify**:
- Create: `src/libslic3r/Fill/FillDiamond.cpp`
- Create: `src/libslic3r/Fill/FillDiamond.hpp`
- Modify: `src/libslic3r/Fill/FillBase.cpp`
- Modify: `src/libslic3r/PrintConfig.hpp`

**Step 1**: Add enum value

```cpp
// File: src/libslic3r/PrintConfig.hpp
// Find: enum InfillPattern

enum InfillPattern : int {
    ipMonotonic, ipMonotonicLine,
    ipRectilinear, ipAlignedRectilinear, ipZigZag, ipCrossZag, ipLockedZag,
    // ... existing patterns ...
    ipDiamond,        // ← ADD THIS
    ipCount,
};
```

**Step 2**: Create header file

```cpp
// File: src/libslic3r/Fill/FillDiamond.hpp
#ifndef slic3r_FillDiamond_hpp_
#define slic3r_FillDiamond_hpp_

#include "../libslic3r.h"
#include "FillBase.hpp"

namespace Slic3r {

class FillDiamond : public Fill
{
public:
    FillDiamond() {}
    Fill* clone() const override { return new FillDiamond(*this); }

protected:
    void _fill_surface_single(
        const FillParams                &params,
        unsigned int                     thickness_layers,
        const std::pair<float, Point>   &direction,
        ExPolygon                        expolygon,
        Polylines                       &polylines_out) override;
};

} // namespace Slic3r

#endif // slic3r_FillDiamond_hpp_
```

**Step 3**: Implement the pattern

```cpp
// File: src/libslic3r/Fill/FillDiamond.cpp
#include "FillDiamond.hpp"
#include "../Geometry.hpp"
#include "../ClipperUtils.hpp"

namespace Slic3r {

void FillDiamond::_fill_surface_single(
    const FillParams                &params,
    unsigned int                     thickness_layers,
    const std::pair<float, Point>   &direction,
    ExPolygon                        expolygon,
    Polylines                       &polylines_out)
{
    // Rotate to align with direction
    expolygon.rotate(-direction.first);
    
    BoundingBox bb = expolygon.contour.bounding_box();
    coord_t spacing = scale_(this->spacing);
    
    // Generate diamond pattern
    Polylines lines;
    for (coord_t x = bb.min.x(); x <= bb.max.x(); x += spacing) {
        for (coord_t y = bb.min.y(); y <= bb.max.y(); y += spacing) {
            // Create diamond shape centered at (x, y)
            Point center(x, y);
            coord_t half_size = spacing / 2;
            
            Polyline diamond;
            diamond.append(Point(x, y - half_size));      // Top
            diamond.append(Point(x + half_size, y));      // Right
            diamond.append(Point(x, y + half_size));      // Bottom
            diamond.append(Point(x - half_size, y));      // Left
            diamond.append(Point(x, y - half_size));      // Close
            
            lines.push_back(diamond);
        }
    }
    
    // Clip to shape
    Polylines clipped = intersection_pl(lines, to_polygons(expolygon));
    
    // Rotate back
    for (Polyline &pl : clipped)
        pl.rotate(direction.first);
    
    polylines_out.insert(polylines_out.end(), clipped.begin(), clipped.end());
}

} // namespace Slic3r
```

**Step 4**: Register the pattern

```cpp
// File: src/libslic3r/Fill/FillBase.cpp
#include "FillDiamond.hpp"  // Add include

Fill* Fill::new_from_type(const InfillPattern type)
{
    switch (type) {
        // ... existing cases ...
        case ipDiamond:              return new FillDiamond();  // ADD THIS
        // ... rest of cases ...
    }
}
```

**Step 5**: Add to CMakeLists.txt

```cmake
# File: src/libslic3r/CMakeLists.txt
# Find the Fill directory source list and add:
    Fill/FillDiamond.cpp
    Fill/FillDiamond.hpp
```

**Rebuild and test**:
```bash
./build_linux.sh -cs  # Clean build recommended for new files
./build/package/bin/orca-slicer
```

---

### Example 3: Add Custom Calibration Test

**Goal**: Add a new "overhang test" calibration

**Difficulty**: ⭐⭐ Intermediate

**Files to modify**:
- `src/libslic3r/calib.hpp` - Add enum
- `src/slic3r/GUI/CalibrationWizard.cpp` - Add UI
- Create test model in `resources/calib/overhang/`

**Code example**:

```cpp
// File: src/libslic3r/calib.hpp

enum class CalibMode : int {
    Calib_None = 0,
    // ... existing calibrations ...
    Calib_Overhang_Test,  // ← ADD THIS
};
```

Then create the calibration logic and UI following existing patterns in `CalibrationWizard.cpp`.

---

### Example 4: Modify Application Branding

**Goal**: Change app name, icon, and version display

**Difficulty**: ⭐ Beginner

**Files to modify**:
- `version.inc` - App name and version
- `resources/images/` - Replace icons
- `src/slic3r/GUI/GUI_App.cpp` - App title

```cpp
// File: version.inc
set(SLIC3R_APP_NAME "MyCustomSlicer")
set(SLIC3R_APP_KEY "MyCustomSlicer")
set(SoftFever_VERSION "1.0.0-custom")
```

```cpp
// File: src/slic3r/GUI/MainFrame.cpp

void MainFrame::init_menubar()
{
    // Change window title
    SetTitle("MyCustomSlicer - Professional 3D Printing Solution");
}
```

**Replace icons**:
```bash
# Backup originals
cp resources/images/OrcaSlicer.png resources/images/OrcaSlicer.png.bak

# Replace with your custom icon (256x256 PNG)
cp /path/to/your/icon.png resources/images/OrcaSlicer.png
```

---

### Example 5: Add Custom G-code Post-Processing

**Goal**: Automatically add custom G-code comments

**Difficulty**: ⭐⭐ Intermediate

**Files to modify**:
- `src/libslic3r/GCode.cpp`

```cpp
// File: src/libslic3r/GCode.cpp
// Find: std::string GCode::placeholder_parser_process()

std::string GCode::placeholder_parser_process(
    const std::string &name,
    const std::string &templ,
    unsigned int current_extruder_id,
    const DynamicConfig *config_override)
{
    // Existing processing...
    std::string output = /* ... */;
    
    // ADD THIS: Insert custom comments
    output = "; === Custom Build by Your Company ===\n" + output;
    output += "\n; === End Custom Build ===\n";
    
    return output;
}
```

---

## 🔧 Advanced Topics

### Adding New Print Settings

**Goal**: Add a custom parameter to print settings

**Steps**:

1. **Define the setting** in `src/libslic3r/PrintConfig.hpp`:

```cpp
class PrintConfig : public MachineEnvelopeConfig, public GCodeConfig
{
public:
    // ... existing settings ...
    
    // ADD NEW SETTING
    ConfigOptionFloat my_custom_parameter;
    
    PrintConfig() : MachineEnvelopeConfig() {
        this->my_custom_parameter.value = 1.0;
    }
};
```

2. **Register in config options** in `src/libslic3r/PrintConfig.cpp`:

```cpp
void PrintConfigDef::init_fff_params()
{
    // ... existing options ...
    
    ConfigOptionDef* def;
    
    // ADD THIS
    def = this->add("my_custom_parameter", coFloat);
    def->label = L("My Custom Parameter");
    def->tooltip = L("Description of what this parameter does");
    def->sidetext = L("mm");
    def->min = 0;
    def->max = 100;
    def->set_default_value(new ConfigOptionFloat(1.0));
}
```

3. **Add UI control** in `src/slic3r/GUI/Tab.cpp`:

```cpp
void TabPrint::build()
{
    // Find appropriate optgroup and add:
    optgroup->append_single_option_line("my_custom_parameter");
}
```

4. **Use the parameter** in slicing logic:

```cpp
// In src/libslic3r/GCode.cpp or relevant file
double custom_value = config.my_custom_parameter.value;
// Use custom_value in calculations...
```

---

### Creating Custom Printer Profiles

**Goal**: Add support for a new printer model

**Location**: `resources/profiles/YourBrand/`

**Files to create**:
```
resources/profiles/YourBrand/
├── YourBrand.json                    # Vendor info
├── machine/
│   └── YourBrand_ModelX_0.4.json    # Printer config
├── process/
│   ├── 0.20mm_Standard.json         # Print profile
│   └── 0.12mm_Fine.json
└── filament/
    ├── YourBrand_PLA.json           # Material profile
    └── YourBrand_PETG.json
```

**Example printer profile**:

```json
{
    "type": "machine",
    "name": "YourBrand Model X 0.4 nozzle",
    "from": "system",
    "instantiation": "true",
    "inherits": "fdm_machine_common",
    
    "printer_model": "YourBrand Model X",
    "printer_variant": "0.4",
    "default_filament_profile": ["YourBrand Generic PLA"],
    "default_print_profile": "0.20mm Standard @YourBrand",
    
    "nozzle_diameter": ["0.4"],
    "printable_area": [
        "0x0",
        "220x0",
        "220x220", 
        "0x220"
    ],
    "printable_height": "250",
    
    "machine_max_speed_x": ["300"],
    "machine_max_speed_y": ["300"],
    "machine_max_speed_z": ["12"],
    
    "machine_start_gcode": "G28 ; home\nG1 Z15.0 F6000 ; move up",
    "machine_end_gcode": "M104 S0 ; turn off hotend\nM140 S0 ; turn off bed"
}
```

---

## 🧪 Testing Your Changes

### Unit Testing

If you modified core logic in `libslic3r/`:

```bash
# Build with tests
./build_linux.sh -st

# Run all tests
cd build && ctest --output-on-failure

# Run specific tests
./build/tests/libslic3r/libslic3r_tests
./build/tests/fff_print/fff_print_tests
```

### Manual Testing Checklist

- [ ] Application starts without crashes
- [ ] Modified functionality works as expected
- [ ] No regressions in existing features
- [ ] UI changes look correct on different themes
- [ ] Test with multiple printer profiles
- [ ] Test slicing various models
- [ ] Check G-code output validity
- [ ] Verify no memory leaks (valgrind)

### Test Slicing

```bash
# Quick slice test
./build/package/bin/orca-slicer \
    --load resources/handy_models/testcube.stl \
    --output test.gcode

# Validate G-code
grep "^G[01] " test.gcode | wc -l  # Count move commands
head -100 test.gcode                # Check header
tail -50 test.gcode                 # Check footer
```

---

## 🤝 Contributing Back

### Before Opening a PR

1. **Ensure code quality**:
   ```bash
   # Format code
   clang-format -i src/path/to/modified/file.cpp
   
   # Check for warnings
   ./build_linux.sh -C -s  # Colored output
   ```

2. **Write clear commit messages**:
   ```
   feat: Add diamond infill pattern
   
   - Implemented new diamond-shaped infill
   - Added UI controls for pattern selection
   - Updated documentation
   ```

3. **Test thoroughly**:
   - Run all unit tests
   - Test on actual printer if possible
   - Check different build configurations

4. **Update documentation**:
   - Add comments to complex code
   - Update README if needed
   - Add wiki page if major feature

### Fork & PR Workflow

```bash
# 1. Fork on GitHub
# Visit: https://github.com/OrcaSlicer/OrcaSlicer

# 2. Add upstream remote
git remote add upstream https://github.com/OrcaSlicer/OrcaSlicer.git

# 3. Create feature branch
git checkout -b feature/my-awesome-feature

# 4. Make changes and commit
git add .
git commit -m "feat: My awesome feature"

# 5. Push to your fork
git push origin feature/my-awesome-feature

# 6. Open PR on GitHub
# Visit your fork and click "New Pull Request"

# 7. Address review feedback
git commit --amend  # Or make new commits
git push --force-with-lease origin feature/my-awesome-feature
```

---

## 📚 Learning Resources

### Understanding the Codebase

**Start here**:
1. `CLAUDE.md` - Architecture overview
2. `AGENTS.md` - Coding conventions
3. `tests/CLAUDE.md` - Testing guidelines

**Key files to understand**:
- `src/libslic3r/Print.cpp` - Main slicing orchestration
- `src/libslic3r/PrintConfig.cpp` - All configuration options
- `src/libslic3r/GCode.cpp` - G-code generation
- `src/slic3r/GUI/Plater.cpp` - Main GUI component

### Design Patterns Used

- **Factory Pattern**: `Fill::new_from_type()`
- **Strategy Pattern**: Beading strategies in Arachne
- **Observer Pattern**: Configuration updates
- **Command Pattern**: G-code generation

### Useful Tools

```bash
# Code navigation
sudo apt install ctags
ctags -R src/

# Code search
sudo apt install silversearcher-ag
ag "ipGyroid" src/

# Static analysis
sudo apt install cppcheck
cppcheck --enable=all src/libslic3r/

# Memory checking
valgrind --leak-check=full ./build/package/bin/orca-slicer
```

---

## 🎓 Common Customization Scenarios

### Scenario 1: Add Company Branding

- Modify `version.inc`
- Replace icons in `resources/images/`
- Update `About` dialog in `GUI/AboutDialog.cpp`
- Add custom startup message
- Modify window titles

### Scenario 2: Optimize for Specific Printer

- Create custom profile in `resources/profiles/`
- Adjust default speeds and accelerations
- Fine-tune retraction settings
- Add custom start/end G-code
- Set up adaptive bed mesh

### Scenario 3: Add Research Feature

- Implement algorithm in `libslic3r/`
- Add configuration options in `PrintConfig.*`
- Create UI controls in `GUI/Tab.cpp`
- Write unit tests in `tests/`
- Document in wiki

### Scenario 4: Integrate with Custom Firmware

- Modify G-code generation in `libslic3r/GCode.cpp`
- Add firmware-specific commands
- Handle custom responses
- Test with actual hardware
- Document firmware requirements

---

## ✅ Customization Checklist

Before releasing your customized build:

- [ ] All changes compiled without warnings
- [ ] Ran full test suite successfully
- [ ] Tested on multiple platforms (if applicable)
- [ ] Updated version.inc with custom version
- [ ] Replaced icons and branding
- [ ] Documented changes for users
- [ ] Created installation instructions
- [ ] Set up issue tracking (if distributing)
- [ ] Complied with AGPL license requirements
- [ ] Considered contributing useful changes back

---

**Happy Customizing! 🚀**

Need help? Check `DEVELOPMENT_GUIDE.md` for build instructions.
