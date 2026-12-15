# AdsPlus CocoaPods Specs

AdsPlus SDK 的 CocoaPods 索引源，二进制产物通过对应仓库的固定 Git 标签下载。

在 Podfile 中配置：

```ruby
source 'https://github.com/adsplusteam/adsplus-ios-specs.git'
source 'https://cdn.cocoapods.org/'

platform :ios, '13.0'
use_frameworks!

target 'YourApp' do
  pod 'AdsPlus-Global', '4.4.3'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    next unless target.name == 'AppMetricaLibraryAdapter'
    target.build_configurations.each do |config|
      config.build_settings['BUILD_LIBRARY_FOR_DISTRIBUTION'] = 'NO'
    end
  end
end
```

运行 `pod install --repo-update`。海外 4.4.3 自动依赖 ADPADX 1.0.1 和 ADPLogProducer 1.0.0，不依赖 AliyunLogProducer 或 FFmpegKit。

仅提供 arm64 真机和 arm64 模拟器二进制。第三方广告 SDK 的依赖继续由 CocoaPods CDN 提供。
