# Fixing VRChat Avatar Builds on Linux (Unity Collections Issue)

## Problem
When building VRChat avatars on Linux with Unity 2022.3.22f1, you'll encounter compiler errors in the Unity Collections package:
```
error CS7036: There is no argument given that corresponds to the required formal parameter 'safety' of 'NativeArray<T>.ReadOnly.ReadOnly(void*, int, ref AtomicSafetyHandle)'
```

## Solution

### Step 1: Create a Local Editable Copy of Collections Package

1. **Close Unity completely**

2. **Copy the Collections package to local packages:**
```bash
cp -r Library/PackageCache/com.unity.collections@2.2.1 Packages/com.unity.collections
```

3. **Edit `Packages/manifest.json`** and change the Collections dependency to:
```json
"com.unity.collections": "file:com.unity.collections",
```

Instead of:
```json
"com.unity.collections": "2.2.1",
```

### Step 2: Patch NativeList.cs

1. **Edit the local Collections package:**
```bash
nvim Packages/com.unity.collections/Unity.Collections/NativeList.cs
```

2. **Find the `AsReadOnly()` function** (around line 842-850) and replace it with:
```cs
public NativeArray<T>.ReadOnly AsReadOnly()
{
#if ENABLE_UNITY_COLLECTIONS_CHECKS
    return new NativeArray<T>.ReadOnly(m_ListData->Ptr, m_ListData->Length, ref m_Safety);
#else
    var dummySafety = new AtomicSafetyHandle();
    return new NativeArray<T>.ReadOnly(m_ListData->Ptr, m_ListData->Length, ref dummySafety);
#endif
}
```

3. **Find the `AsParallelReader()` function** (around line 852-860) and replace it with:
```cs
public NativeArray<T>.ReadOnly AsParallelReader()
{
#if ENABLE_UNITY_COLLECTIONS_CHECKS
    return new NativeArray<T>.ReadOnly(m_ListData->Ptr, m_ListData->Length, ref m_Safety);
#else
    var dummySafety = new AtomicSafetyHandle();
    return new NativeArray<T>.ReadOnly(m_ListData->Ptr, m_ListData->Length, ref dummySafety);
#endif
}
```

4. **Save the file**

### Step 3: Fix VRCTools.cs (Linux IPC Issue)

1. **Edit VRCTools.cs:**
```bash
nvim Packages/com.vrchat.base/Editor/VRCSDK/Dependencies/VRChat/API/VRCTools.cs
```

2. **Find the `IncreaseSendBuffer` function** (around line 88-90) and add `return;` at the start:
```cs
internal static async Task IncreaseSendBuffer(Uri targetUrl, Task sendRequest,
    CancellationToken cancellationToken)
{
    return; // Add this line - skips Windows-only named pipe code
    
    // ... rest of function
}
```

3. **Save the file**

### Step 4: Reopen Unity and Build

1. **Reopen Unity**
2. Let it recompile scripts (you may see a warning about "Unreachable code detected" - this is expected and harmless)
3. Try building your avatar

## Why This Works

- **The Collections fix:** Unity 2022.3.22f1 on Linux always requires a 3-parameter constructor for `NativeArray<T>.ReadOnly`, but the `m_Safety` field only exists when `ENABLE_UNITY_COLLECTIONS_CHECKS` is defined. We create a dummy safety handle for builds where checks are disabled.

- **The VRCTools fix:** The `IncreaseSendBuffer` function uses Windows-specific named pipes that don't work on Linux. Adding `return;` skips this Windows-only code.

## Important Notes

- Your `Packages/com.unity.collections` folder is now a local modified copy
- **Backup this modified NativeList.cs file** - you may need to reapply the fix if the package gets reset
- This fix is specific to Unity 2022.3.22f1 on Linux with VRChat SDK
- If you create a new project, you'll need to repeat these steps

## Backup Your Fix

```bash
# Save a copy of your patched file
cp Packages/com.unity.collections/Unity.Collections/NativeList.cs ~/vrchat-nativelist-fix.cs
```
