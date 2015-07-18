Windows.hをincludeすると、DWORDが競合してエラーが発生します。

以下のように、AllowWindowsPlatformTypes.hで囲む必要があります。

#include "AllowWindowsPlatformTypes.h" 

#include "windows.h"

#include "HideWindowsPlatformTypes.h"
