Welcome to the CrystalDiskInfoPwsh wiki!

## 注目すべき構造体

BOOLはtypedef int BOOLとなっているのですべて4byte.
UINTは4byte.
UINT64は8byte.

```cpp
typedef struct {
	UINT uStructSize;
	UINT uStructVersion;
	UINT uDiskNum;
	int iPhysicalDrive;
	UINT64 uDriveSize64;
	DWORD uDriveSize;
	BYTE isSSD;
	BYTE isNVMe;
	BYTE reserved1;
	BYTE reserved2;
	char sModel[41];
	char sSerialNumber[21];
	char sFirmwareRev[9];
	char sSpeed[60];
	BYTE reserved3[93];
} AMD_RC2_IDENTIFY;
```

## DLL memo


### C:\Program Files\CrystalDiskInfo\CdiResource\dll\AMD_RC2t7x64.dll

```cpp
UINT AMD_RC2_GetDrives() // windows os側で管理しているインデクス番号。１から始まる連番でpowershellでGet-Diskで見れる番号と一緒。
BOOL AMD_RC2_GetIdentify([out] AMD_RC2_IDENTIFY* st_id) // ディスクの基本的な情報を取得する(SSDか、HDDかとか。シリアルナンバーとか。)
BOOL AMD_RC2_GetSmartData
AMD_RC2_GetStatus
void AMD_RC2_Init() // LoadLibraryWで呼び出した後に必ず実行
AMD_RC2_Reload 
```

### C:\Program Files\CrystalDiskInfo\CdiResource\dll\JMB39x64.dll

```cpp
pGetDllVersionJMB39X
pGetControllerCountJMB39X
pGetSmartInfoJMB39X
pGetIdentifyInfoJMB39X
```
