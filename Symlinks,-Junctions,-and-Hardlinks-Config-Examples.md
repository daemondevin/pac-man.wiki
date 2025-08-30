# Symbolic Links and Junctions Configuration Examples

## Link Types Overview

The `SymlinksJunctions` segment supports three types of Windows file system links:

### **1. Symbolic Links (Symlinks)**
- Can point to files or directories
- Support relative and absolute paths  
- Work across volumes and network paths
- Require "Create symbolic links" privilege or admin rights
- Available on Windows Vista+

### **2. Directory Junctions**
- Point to directories only
- NTFS file system required
- Work locally only (same computer)
- No special privileges required
- Available on Windows 2000+

### **3. Hard Links**
- Point to files only (not directories)
- Must be on the same volume
- Share the same file data
- No special privileges required
- Available on Windows NT+

---

## Configuration Examples

### Example 1: Portable Application Data Redirection

```ini
; Redirect user documents to portable data directory
[SymLink1]
LinkPath=%USERPROFILE%\Documents\MyAppDocuments
TargetPath=%PortableApps.comDocuments%
Type=directory
IfExists=backup
Required=true
Relative=false
Temporary=true

; Redirect application config to portable location
[SymLink2]
LinkPath=%APPDATA%\MyApp
TargetPath=%PAL:DataDir%\Config
Type=directory
IfExists=backup
Required=true
Temporary=true
```

### Example 2: System Integration with Junctions

```ini
; Create junction for program data
[Junction1]
JunctionPath=C:\ProgramData\MyPortableApp
TargetPath=%PAL:DataDir%\ProgramData
IfExists=replace
Required=false
Temporary=true

; Junction for shared libraries
[Junction2]
JunctionPath=C:\MyApp\Libraries
TargetPath=%PAL:AppDir%\SharedLibs
IfExists=backup
Required=true
Temporary=true
```

### Example 3: Configuration File Sharing with Hard Links

```ini
; Share main config file
[HardLink1]
LinkPath=%APPDATA%\MyApp\config.ini
TargetPath=%PAL:DataDir%\config.ini
IfExists=backup
Required=true
Temporary=true

; Share license file
[HardLink2]
LinkPath=%COMMONPROGRAMFILES%\MyApp\license.dat
TargetPath=%PAL:DataDir%\license.dat
IfExists=skip
Required=false
Temporary=false
```

### Example 4: Development Environment Setup

```ini
; Link source code directory
[SymLink1]
LinkPath=C:\Source\MyProject
TargetPath=%PAL:DataDir%\Source
Type=directory
IfExists=backup
Required=true
Relative=false
Temporary=true

; Link build output
[Junction1]
JunctionPath=C:\Build\Output
TargetPath=%PAL:DataDir%\Build
IfExists=replace
Required=false
Temporary=true

; Share common headers
[HardLink1]
LinkPath=C:\Include\common.h
TargetPath=%PAL:AppDir%\Include\common.h
IfExists=skip
Required=false
Temporary=true
```

### Example 5: Media Application with Asset Links

```ini
; Link media library
[SymLink1]
LinkPath=%USERPROFILE%\Videos\MyMediaApp
TargetPath=%PortableApps.comVideos%\MyMediaApp
Type=directory
IfExists=backup
Required=false
Relative=true
Temporary=true

; Junction for cache directory
[Junction1]
JunctionPath=%LOCALAPPDATA%\MyMediaApp\Cache
TargetPath=%PAL:DataDir%\Cache
IfExists=replace
Required=false
Temporary=true

; Hard link for database file
[HardLink1]
LinkPath=%APPDATA%\MyMediaApp\media.db
TargetPath=%PAL:DataDir%\media.db
IfExists=backup
Required=true
Temporary=true
```

### Example 6: Application Integration

```ini
; System-wide config junction
[Junction1]
JunctionPath=C:\ProgramData\MyApp
TargetPath=%PAL:DataDir%\MyApp
IfExists=backup
Required=true
Temporary=false

; User profile integration
[SymLink1]
LinkPath=%USERPROFILE%\MyAppWorkspace
TargetPath=%PAL:DataDir%\Workspace
Type=directory
IfExists=backup
Required=true
Relative=false
Temporary=true

; Shared configuration file
[HardLink1]
LinkPath=C:\Windows\System32\MyApp.conf
TargetPath=%PAL:DataDir%\system.conf
IfExists=skip
Required=false
Temporary=false
```

### Example 7: Plugin System with Multiple Links

```ini
; Main plugins directory
[SymLink1]
LinkPath=%PROGRAMFILES%\MyApp\Plugins
TargetPath=%PAL:AppDir%\Plugins
Type=directory
IfExists=replace
Required=true
Temporary=true

; User plugins directory  
[SymLink2]
LinkPath=%APPDATA%\MyApp\Plugins
TargetPath=%PAL:DataDir%\UserPlugins
Type=directory
IfExists=backup
Required=false
Temporary=true

; Shared plugin config
[HardLink1]
LinkPath=%APPDATA%\MyApp\plugins.conf
TargetPath=%PAL:DataDir%\plugins.conf
IfExists=backup
Required=false
Temporary=true
```

### Example 8: Cross-Platform Compatibility

```ini
; Unix-style paths using junctions
[Junction1]
JunctionPath=C:\usr\local\myapp
TargetPath=%PAL:AppDir%
IfExists=replace
Required=false
Temporary=true

[Junction2]
JunctionPath=C:\var\lib\myapp
TargetPath=%PAL:DataDir%
IfExists=replace
Required=false
Temporary=true

[Junction3]
JunctionPath=C:\etc\myapp
TargetPath=%PAL:DataDir%\Config
IfExists=backup
Required=false
Temporary=true
```

---

## Advanced Scenarios

### Relative vs Absolute Links

**Absolute Links:**
```ini
[SymLink1]
LinkPath=%USERPROFILE%\MyApp
TargetPath=%PAL:DataDir%\UserData
Relative=false
# Creates: C:\Users\John\MyApp -> D:\PortableApps\MyApp\Data\UserData
```

**Relative Links:**
```ini
[SymLink1]
LinkPath=%USERPROFILE%\MyApp
TargetPath=%PAL:DataDir%\UserData
Relative=true
# Creates: C:\Users\John\MyApp -> ..\..\PortableApps\MyApp\Data\UserData
```

### Persistent vs Temporary Links

**Temporary (Default):**
```ini
[SymLink1]
LinkPath=C:\MyApp\Data
TargetPath=%PAL:DataDir%
Temporary=true
# Removed when application exits
```

**Persistent:**
```ini
[SymLink1]
LinkPath=C:\MyApp\Data
TargetPath=%PAL:DataDir%
Temporary=false
# Remains after application exits
```

### Conflict Resolution Strategies

**Skip Existing:**
```ini
[SymLink1]
LinkPath=%APPDATA%\MyApp
TargetPath=%PAL:DataDir%
IfExists=skip
# Won't modify existing files/directories
```

**Backup and Replace:**
```ini
[SymLink1]
LinkPath=%APPDATA%\MyApp
TargetPath=%PAL:DataDir%
IfExists=backup
# Backs up existing files/directories, restores on exit
```

**Force Replace:**
```ini
[SymLink1]
LinkPath=%APPDATA%\MyApp
TargetPath=%PAL:DataDir%
IfExists=replace
# Overwrites existing files/directories (no backup)
```

---

## Best Practices

### **1. Link Type Selection:**
- **Symbolic Links**: Use for maximum flexibility and cross-volume support
- **Junctions**: Use for local directory redirection when symbolic links aren't available
- **Hard Links**: Use for sharing individual files on the same volume

### **2. Permission Management:**
- Test for symbolic link creation privileges before attempting
- Use junctions as fallback when symbolic links fail
- Consider User Account Control (UAC) implications

### **3. Error Handling:**
- Always mark critical links as `Required=true`
- Provide fallback strategies for failed link creation
- Validate target existence before creating links

### **4. Temporary vs Persistent:**
- Use `Temporary=true` for most portable app scenarios
- Use `Temporary=false` only for system integration that should persist
- Consider user expectations and system cleanup

### **5. Path Planning:**
- Avoid circular references
- Plan link hierarchies carefully
- Consider case sensitivity and path length limits
- Test on different file systems (NTFS vs FAT32)

### **6. Backup Strategy:**
- Always use `IfExists=backup` for user data areas
- Use `IfExists=replace` for temporary system locations
- Use `IfExists=skip` for optional integrations
