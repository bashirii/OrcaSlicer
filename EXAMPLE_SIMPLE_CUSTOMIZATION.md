# 🎬 Practical Example: Simple OrcaSlicer Customization

This is a complete, tested example showing how to make a simple but visible customization to OrcaSlicer.

---

## 🎯 Goal: Change Application Version String Display

We'll modify the version display in the "About" dialog to show "Custom Build" with your organization name.

**Difficulty**: ⭐ Beginner  
**Time**: ~10 minutes  
**Skills**: Basic C++ editing, building from source

---

## 📸 What We're Changing

**Before:**
```
OrcaSlicer 2.3.2-beta
Build abc123def
```

**After:**
```
OrcaSlicer 2.3.2-beta [CUSTOM BUILD]
Build abc123def - Custom Build by YourCompany
```

---

## 🛠️ Step-by-Step Instructions

### Step 1: Locate the About Dialog Source

The About dialog is in: `src/slic3r/GUI/AboutDialog.cpp`

```bash
# View the file to understand structure
grep -n "version_string" src/slic3r/GUI/AboutDialog.cpp
```

You'll see around line 242-250 where version strings are created.

---

### Step 2: Backup Original File

```bash
cd /home/bashiri/dev/zib/dev/Work/C\ and\ C++/RedSlicer/OrcaSlicer
cp src/slic3r/GUI/AboutDialog.cpp src/slic3r/GUI/AboutDialog.cpp.backup
```

---

### Step 3: Edit the Version String

Open `src/slic3r/GUI/AboutDialog.cpp` and find this code around **line 243**:

```cpp
auto          version_string = std::string(SoftFever_VERSION);
wxStaticText* version = new wxStaticText(this, wxID_ANY, version_string.c_str(), wxDefaultPosition, wxDefaultSize);
wxStaticText* credits_string = new wxStaticText(this, wxID_ANY, wxString::Format("Build %s", std::string(GIT_COMMIT_HASH)), wxDefaultPosition, wxDefaultSize);
```

**Replace with:**

```cpp
// CUSTOM BUILD: Add organization branding
auto version_string = std::string(SoftFever_VERSION) + " [CUSTOM BUILD]";
wxStaticText* version = new wxStaticText(this, wxID_ANY, version_string.c_str(), wxDefaultPosition, wxDefaultSize);
wxStaticText* credits_string = new wxStaticText(this, wxID_ANY, 
    wxString::Format("Build %s - Custom Build by YourCompany", std::string(GIT_COMMIT_HASH)), 
    wxDefaultPosition, wxDefaultSize);
```

**Change "YourCompany" to your actual organization name.**

---

### Step 4: Rebuild the Application

**Option A: Quick Rebuild (1-3 minutes)**

Since we only changed GUI code, we can do a quick rebuild:

```bash
cd /home/bashiri/dev/zib/dev/Work/C\ and\ C++/RedSlicer/OrcaSlicer
./build_linux.sh -s
```

**Option B: Full Rebuild (if quick rebuild fails)**

```bash
./build_linux.sh -cs
```

**Expected output:**
```
Building OrcaSlicer
[====================] 100%
✓ Build completed successfully
Binary: build/package/bin/orca-slicer
```

---

### Step 5: Test Your Changes

Launch the customized build:

```bash
./build/package/bin/orca-slicer
```

**In the application:**

1. Click **Help** menu (or press F1)
2. Click **About OrcaSlicer**
3. You should see your custom version string!

---

## 🔍 Verify the Changes

### Check the Binary Version

```bash
strings build/package/bin/orca-slicer | grep "CUSTOM BUILD"
```

Should output:
```
[CUSTOM BUILD]
Custom Build by YourCompany
```

### Check Build Success

```bash
# Check binary exists and is recent
ls -lh build/package/bin/orca-slicer

# Should show current date/time
```

---

## 🎨 Going Further: More Customizations

Now that you've made your first change, try these:

### Variation 1: Change Application Name

Edit `version.inc` (line 4):

```cmake
set(SLIC3R_APP_NAME "MyCustomSlicer")
```

Then rebuild:
```bash
./build_linux.sh -cs  # Full rebuild needed for CMake changes
```

---

### Variation 2: Add Custom About Text

In `src/slic3r/GUI/AboutDialog.cpp`, find the text list around **line 273**:

```cpp
std::vector<wxString> text_list;
text_list.push_back(_L("OrcaSlicer is based on BambuStudio, PrusaSlicer, and SuperSlicer."));
text_list.push_back(_L("BambuStudio is originally based on PrusaSlicer by PrusaResearch."));
```

**Add your custom message:**

```cpp
std::vector<wxString> text_list;
text_list.push_back(_L("This is a custom build for YourCompany Research Division."));
text_list.push_back(_L("Optimized for our specific printer configurations."));
text_list.push_back(_L("OrcaSlicer is based on BambuStudio, PrusaSlicer, and SuperSlicer."));
text_list.push_back(_L("BambuStudio is originally based on PrusaSlicer by PrusaResearch."));
```

---

### Variation 3: Change Window Title

Edit `src/slic3r/GUI/MainFrame.cpp`, find the constructor around **line 274**:

```cpp
MainFrame::MainFrame() :
DPIFrame(NULL, wxID_ANY, "", wxDefaultPosition, wxDefaultSize, BORDERLESS_FRAME_STYLE, "mainframe")
```

The title is set elsewhere. Search for where SetTitle or update_title is called.

Actually, looking at the code, `update_title()` at line 1018 is empty:

```cpp
void MainFrame::update_title()
{
    return;
}
```

**Add custom title:**

```cpp
void MainFrame::update_title()
{
    SetTitle("MyCustomSlicer - Professional 3D Printing");
    return;
}
```

---

## 🧪 Testing Checklist

After making changes, verify:

- [ ] Application starts without crashing
- [ ] About dialog opens (Help → About)
- [ ] Custom text appears correctly
- [ ] All existing functionality still works
- [ ] No build warnings or errors

---

## ⚠️ Troubleshooting

### Build Fails with Errors

**Syntax error in AboutDialog.cpp:**

```
error: expected ';' before 'wxStaticText'
```

**Solution:** Check that you closed all parentheses and quotes correctly.

```bash
# Restore backup and try again
cp src/slic3r/GUI/AboutDialog.cpp.backup src/slic3r/GUI/AboutDialog.cpp
```

---

### Application Crashes on Startup

**Check build log for warnings:**

```bash
./build_linux.sh -s 2>&1 | grep -i warning
```

**Run with debugger:**

```bash
gdb ./build/package/bin/orca-slicer
run
# When it crashes:
bt  # Show backtrace
```

---

### Changes Don't Appear

**Ensure you're running the correct binary:**

```bash
which orca-slicer  # Should NOT point to system install
./build/package/bin/orca-slicer  # Use explicit path
```

**Check file was actually modified:**

```bash
grep "CUSTOM BUILD" src/slic3r/GUI/AboutDialog.cpp
```

Should show your changes.

---

## 🎓 What You Learned

✅ **Basics of OrcaSlicer build system**
- Quick rebuild with `./build_linux.sh -s`
- Full rebuild with `./build_linux.sh -cs`

✅ **Code structure**
- GUI code in `src/slic3r/GUI/`
- About dialog in `AboutDialog.cpp`
- Version info in `version.inc`

✅ **Development workflow**
- Edit source files
- Rebuild quickly
- Test immediately
- Iterate

✅ **wxWidgets basics**
- `wxStaticText` for labels
- `wxString` for text
- Dialog construction

---

## 📚 Next Steps

Now that you've made your first customization:

1. **Read** `CUSTOMIZATION_GUIDE.md` for more advanced examples
2. **Study** the existing code patterns in `src/slic3r/GUI/`
3. **Experiment** with small changes
4. **Test** thoroughly before distributing

---

## 🤝 License Compliance

OrcaSlicer is licensed under **GNU AGPL v3**. Your customized version must:

✅ Keep all copyright notices  
✅ Distribute source code with binaries  
✅ Use same AGPL v3 license  
✅ Document your modifications  

See [LICENSE.txt](LICENSE.txt) for details.

---

**Happy Customizing! 🎨**

Questions? Check `DEVELOPMENT_GUIDE.md` or examine existing code patterns.
