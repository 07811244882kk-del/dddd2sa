# 1. روح لمكان الملف اللي نزلته
cd ~/Downloads

# 2. فك الضغط
unzip -o PhotoSync_Mac_Build.zip
cd ps_gh

# 3. شغّل السكربت (يركب الأدوات ويفتح Xcode)
chmod +x BUILD_ON_MAC.sh
./BUILD_ON_MAC.sh



cd ~/Downloads/ps_gh

# تثبيت Homebrew (إنتل)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# بعد ما يخلص
eval "$(/usr/local/bin/brew shellenv)"

brew install xcodegen
xcodegen generate
open PhotoSync.xcodeproj
