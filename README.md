# Meld CocoaPods specs

CocoaPods trunk became read-only on 2026-12-02, so new Meld SDK versions are published here.

Add both sources to the top of your Podfile, Meld first:

```ruby
source 'https://github.com/meldeng/Specs.git'
source 'https://cdn.cocoapods.org/'
```

Expo apps get these lines from the `@meldcrypto/react-native-sdk/plugin` config plugin.

Swift Package Manager needs none of this: add `https://github.com/meldeng/meldsdk-ios` and pick a version.
