# AdsPlus CocoaPods Specs

AdsPlus SDK 的 CocoaPods 索引源，二进制产物通过对应仓库的固定 Git 标签下载。

在 Podfile 中配置：

```ruby
source 'https://github.com/adsplusteam/adsplus-ios-specs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '13.0'
use_frameworks!

target 'YourApp' do
  pod 'AdsPlus-Global', '4.4.4'
end
```

运行 `pod install --repo-update`。海外 4.4.4 自动依赖 ADPADX 1.0.1 和 ADPLogProducer 1.0.0，不依赖 AliyunLogProducer 或 FFmpegKit。

海外 4.4.4 已移除 GroMore、AppLovin/MAX 和 Yandex，不再需要 AppMetricaLibraryAdapter 的兼容设置。仍使用 4.4.3 的宿主须保留该目标的 `BUILD_LIBRARY_FOR_DISTRIBUTION = NO`。

仅提供 arm64 真机和 arm64 模拟器二进制。第三方广告 SDK 的依赖继续由 CocoaPods CDN 提供。
