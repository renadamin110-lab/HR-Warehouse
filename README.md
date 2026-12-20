
#define MyAppName "HR Warehouse"
#define MyAppVersion "2.0"
#define MyAppExeName "HR_Warehouse.exe"

[Setup]
AppId={{A7B2F3D4-9C1E-4B65-8F22-91D4B1C0A620}
AppName={#MyAppName}
AppVersion={#MyAppVersion}
DefaultDirName={autopf}\HR Warehouse
DefaultGroupName=HR Warehouse
OutputDir=Installer
OutputBaseFilename=HR_Warehouse_Setup
SetupIconFile=HR_Warehouse.ico
UninstallDisplayIcon={app}\{#MyAppExeName}
ArchitecturesInstallIn64BitMode=x64
PrivilegesRequired=admin
Compression=lzma2
SolidCompression=yes
WizardStyle=modern

[Files]
Source: "dist\HR_Warehouse.exe"; DestDir: "{app}"; Flags: ignoreversion

[Icons]
Name: "{autoprograms}\HR Warehouse"; Filename: "{app}\{#MyAppExeName}"
Name: "{autodesktop}\HR Warehouse"; Filename: "{app}\{#MyAppExeName}"; Tasks: desktopicon

[Tasks]
Name: "desktopicon"; Description: "إنشاء اختصار على سطح المكتب"; GroupDescription: "اختصارات إضافية:"

[Run]
Filename: "{app}\{#MyAppExeName}"; Description: "تشغيل HR Warehouse"; Flags: nowait postinstall skipifsilent
