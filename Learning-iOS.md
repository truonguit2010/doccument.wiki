## Resign Enterprise form Store version or Dev Version.

**Mục đích:** Thay đổi bundle_id và các thông tin trong info.plist sau đó resign lại thành một file ipa mới.

**Các điều cần biết:** 

* File ipa: File ipa để resign và thay đổi thông tin.
* Bundle ID: id mới của ipa khi resign thành ipa mới.
* Provisioning: File provisioning của bạn. Lấy file này từ apple dev. File này phải cùng bundle_id với bundle_id bạn muốn thay đổi.
* entilements file: File này sẽ tự động tạo ra cho bạn, và sẽ tự động xóa đi khi resign xong.
```
#!/bin/sh
# duong dan den thu muc chua file command hien tai
rootdir=$(dirname "$0")

echo +++++++++++++++++++++
echo      Resign IPA
echo +++++++++++++++++++++
echo Enter ipa file path:
read IPA;
echo Enter new bundle id. If don't change it, press Enter to continue.
read PACKAGE_NAME

#thu muc chua file IPA
IPA_DIR="${IPA%/*}"
#ten file ipa
IPA_BASENAME=$(basename $IPA)

echo Unzip file IPA
unzip $IPA

IPA_VERSION=$(/usr/libexec/PlistBuddy -c "Print CFBundleShortVersionString" Payload/YourApp.app/Info.plist)

echo Remove old CodeSignature
rm -r "Payload/YourApp.app/_CodeSignature" "Payload/YourApp.app/CodeResources" 2> /dev/null | true

echo Replace embedded mobile provisioning profile
cp "$rootdir/Your_App_Provisioning.mobileprovision" "Payload/YourApp.app/embedded.mobileprovision"

echo Create entilements file
security cms -D -i Payload/YourApp.app/embedded.mobileprovision > provision.plist
codesign -d --entitlements :entitlements.plist Payload/*.app
FULL_APP_ID=`/usr/libexec/PlistBuddy -c "Print :Entitlements:application-identifier" provision.plist`
DEV_TEAM_ID=`/usr/libexec/PlistBuddy -c "Print :Entitlements:com.apple.developer.team-identifier" provision.plist`
APS_ENVIRONMENT=`/usr/libexec/PlistBuddy -c "Print :Entitlements:aps-environment" provision.plist`
/usr/libexec/PlistBuddy -c "Set :application-identifier $FULL_APP_ID" entitlements.plist
/usr/libexec/PlistBuddy -c "Delete :com.apple.developer.team-identifier" entitlements.plist
/usr/libexec/PlistBuddy -c "Add :com.apple.developer.team-identifier string $DEV_TEAM_ID" entitlements.plist
/usr/libexec/PlistBuddy -c "Set :get-task-allow false" entitlements.plist
/usr/libexec/PlistBuddy -c "Delete :keychain-access-groups:0" entitlements.plist
/usr/libexec/PlistBuddy -c "Add :keychain-access-groups:0 string $FULL_APP_ID" entitlements.plist
/usr/libexec/PlistBuddy -c "Delete :aps-environment" entitlements.plist
/usr/libexec/PlistBuddy -c "Add :aps-environment string $APS_ENVIRONMENT" entitlements.plist


echo Change package name
if [ -n "$PACKAGE_NAME" ]; then
 /usr/libexec/PlistBuddy -c "Set :CFBundleIdentifier $PACKAGE_NAME" "Payload/YourApp.app/Info.plist"
fi

echo Resign
/usr/bin/codesign -f -s "iPhone Distribution: ...." --entitlements entitlements.plist --resource-rules "Payload/YourApp.app/ResourceRules.plist" "Payload/YourApp.app"

echo $IPA_VERSION
echo Re-package
zip -qr "$IPA_DIR/Output_File.ipa" Payload

echo Remove Playload
rm -rf Payload
rm -rf entitlements.plist
rm -rf provision.plist
```

More help:

Thay đổi thông tin nào đó (Thay đổi giá trị define một biến) trong 1 file nào đó

```
if [ -n "$Biến_user_nhập_vào_từ_command_line" ]; then
sed -i "" "s/.*[Tên_trong_file_cần_đổi].*/[Tên_trong_file_cần_đổi]=$Biến_user_nhập_vào_từ_command_line/" Đường_dẫn_đến_file
fi
```