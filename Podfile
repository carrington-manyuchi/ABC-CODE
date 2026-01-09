platform :ios, '13.0'

target 'ABC-CODE' do
  use_frameworks! :linkage => :static

  pod 'Swinject', :inhibit_warnings => true
  pod 'SVProgressHUD'
  pod 'SDWebImageSVGCoder'

  target 'ABC-CODETests' do
    pod 'Cuckoo', '0.12.0', :inhibit_warnings => true
  end

  target 'ABC-CODEUITests' do
    pod 'Swifter', '~> 1.4.5'
  end

  post_install do |installer|
    installer.pods_project.targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['SWIFT_VERSION'] = '5.0'
      end
    end
  end

  ENV['COCOAPODS_DISABLE_STATS'] = 'true'
end
