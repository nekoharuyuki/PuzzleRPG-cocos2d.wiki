## 必要なもの
* Cocos Website: https://www.cocos.com/en/  
Cocos2d-x 4.0をダウンロード  
  
* Homebrew: https://brew.sh/  
下記コマンドを実行
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

* cmakeをインストール  
下記コマンドを実行 
```
brew install cmake
```

## プロジェクト作成
```
$ cocos new HogeGame -p com.HogeGame -l cpp -d ~/
```
  
new : HogeGame がプロジェクト名  
-p : Android のパッケージ名  
-l : 言語、cpp lua js を指定可能  
-d : プロジェクトを作成するディレクトリのパス  

### iosの設定
```
$ <プロジェクトパス>/proj.ios_mac/ios
$ cmake ../.. -GXcode -DCMAKE_SYSTEM_NAME=iOS -DCMAKE_OSX_SYSROOT=iphoneos
```