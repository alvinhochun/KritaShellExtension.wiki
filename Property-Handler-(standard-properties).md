Implemented standard properties:

- `System.Image.Dimensions`
- `System.Image.HorizontalSize`
- `System.Image.VerticalSize`
- `System.Image.HorizontalResolution`
- `System.Image.VerticalResolution`

Registry changes to enable display in Windows Explorer:

	Windows Registry Editor Version 5.00

	[HKEY_CLASSES_ROOT\.kra]
	;@="Krita.Document" ; ProgId, Set by installer, other installer values not listed
	"PerceivedType"="Image"

	; The ProgId should match the one in `.<ext>` as above
	[HKEY_CLASSES_ROOT\Krita.Document]
	"PreviewDetails"="prop:System.DateModified;System.Size;System.DateCreated;*System.Image.Dimensions;*System.OfflineAvailability;*System.OfflineStatus;*System.SharedWith"
	"InfoTip"="prop:System.ItemTypeText;System.Image.Dimensions;*System.Size;System.DateModified"
	"FullDetails"="prop:System.Image.Dimensions;System.Image.HorizontalSize;System.Image.VerticalSize;System.Image.HorizontalResolution;System.Image.VerticalResolution;System.Image.BitDepth;System.PropGroup.FileSystem;System.ItemNameDisplay;System.ItemTypeText;System.ItemFolderPathDisplay;System.Size;System.DateCreated;System.DateModified;System.FileAttributes;*System.OfflineAvailability;*System.OfflineStatus;*System.SharedWith;*System.FileOwner;*System.ComputerName"
	"TypeOverlay"="C:\\Windows\\Installer\\{AF6A4BDD-B912-42DD-972B-986DA81A429A}\\kra_filetype.ico,0"
