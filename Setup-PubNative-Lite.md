## Install PubNativeLite SDK

* [Download](https://drive.google.com/file/d/1NZNZuFzD6uNh40SDSLzAbqtRf_BAB4j8/view?usp=sharing) **PubnativeLite.framework** and add it to your app. For this: 
1. Simply drag and drop the **PubnativeLite.framework** file to **Embedded Binaries** section on project configuration page.
2. Select your target and navigate to the **Build Phases**. Then, add a **Run Script** step to your build steps.

![](https://github.com/pubnative/pubnative-ios-sdk/blob/master/wiki-images/Add-Run-Script.png)

3. Put it after your step to Embed Frameworks, set it to use `/bin/sh` and enter the following script:

```shell
APP_PATH="${TARGET_BUILD_DIR}/${WRAPPER_NAME}"

find "$APP_PATH" -name 'PubnativeLite.framework' -type d | while read -r FRAMEWORK
do
    FRAMEWORK_EXECUTABLE_NAME=$(defaults read "$FRAMEWORK/Info.plist" CFBundleExecutable)
    FRAMEWORK_EXECUTABLE_PATH="$FRAMEWORK/$FRAMEWORK_EXECUTABLE_NAME"
    echo "Executable is $FRAMEWORK_EXECUTABLE_PATH"

    EXTRACTED_ARCHS=()

    for ARCH in $ARCHS
    do
        echo "Extracting $ARCH from $FRAMEWORK_EXECUTABLE_NAME"
        lipo -extract "$ARCH" "$FRAMEWORK_EXECUTABLE_PATH" -o "$FRAMEWORK_EXECUTABLE_PATH-$ARCH"
        EXTRACTED_ARCHS+=("$FRAMEWORK_EXECUTABLE_PATH-$ARCH")
    done

    echo "Merging extracted architectures: ${ARCHS}"
    lipo -o "$FRAMEWORK_EXECUTABLE_PATH-merged" -create "${EXTRACTED_ARCHS[@]}"
    rm "${EXTRACTED_ARCHS[@]}"

    echo "Replacing original executable with thinned version"
    rm "$FRAMEWORK_EXECUTABLE_PATH"
    mv "$FRAMEWORK_EXECUTABLE_PATH-merged" "$FRAMEWORK_EXECUTABLE_PATH"

done
```
## Integrate The Adapters

To use the Adapters in your project, simply import **`PubnativeLite/PubnativeLiteDemo/Adapters`** file and all of its contents to your project.

### Swift Integration

To use the Adapters in your Swift project, ensure that you've imported **`PubnativeLite/PubnativeLiteDemo/Adapters/PNLite-Bridging-Header.h`** to your project and the Objective-C Bridging Header build setting under Swift Compiler - Code Generation has a path to the header

## Initialise SDK

Add the **`PubnativeLite.framework`** to your code.

**Swift:**
```swift
import PubnativeLite
```

**Objective-C:**
```objective-c
#import <PubnativeLite/PubnativeLite.h>
```

In order to initialize a request, you must call **`init()`** before requesting for ads.

### If you are using a version that's **not [GDPR](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/GDPR) compliant**.

**Swift:**
```swift
PubnativeLite.initWithAppToken("<YOUR_APP_TOKEN_HERE>")
```

**Objective-C:**
```objective-c
[PubnativeLite initWithAppToken:@"<YOUR_APP_TOKEN_HERE>"];
```

### If you are using a version that's **[GDPR](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/GDPR) compliant**.

**Swift:**
```swift
PubnativeLite.initWithAppToken("<YOUR_APP_TOKEN_HERE>") { (sucess) in
            print("PubnativeLite initialisation completed")
        }
```

**Objective-C:**
```objective-c
 [PubnativeLite initWithAppToken:@"<YOUR_APP_TOKEN_HERE>" completion:^(BOOL success) {
        if (success) {
            NSLog(@"PubnativeLite initialisation completed");
        }
    }];
```

## Advanced Configurations

There are certain parameters that should be configured in the SDK before doing any type of interaction with it. Ensure to configure these parameters only 1 per session.

### If your app is COPPA compliant:

**Swift:**
```swift
PubnativeLite.setCoppa(Bool)
```

**Objective-C:**
```objective-c
[PubnativeLite setCoppa:BOOL];
```

### Test Mode

In development, you should set Test Mode as **`true`** for our SDK and disable it in the release. It allows not to track impressions and tracks on the server side of development application:

**Swift:**
```swift
PubnativeLite.setTestMode(Bool)
```

**Objective-C:**
```objective-c
[PubnativeLite setTestMode:BOOL];
```

### Targeting

If you want to improve targeting, first configure the **`PNLiteTargetingModel`** object that you want to pass on and then invoke the following method:

**Swift:**
```swift
var targeting = PNLiteTargetingModel()
targeting.age = <AGE>
targeting.interests = <ARRAY_OF_THE_INTERESTS>
targeting.gender = "<GENDER>"     // "f" for female, "m" for male
PubnativeLite.setTargeting(targeting)
```

**Objective-C:**
```objective-c
PNLiteTargetingModel *targeting = [[PNLiteTargetingModel alloc] init];
targeting.age = <AGE>;
targeting.interests = <ARRAY_OF_THE_INTERESTS>;
targeting.gender = "<GENDER>";     // "f" for female, "m" for male
[PubnativeLite setTargeting:targeting];
```

***
**[<- Home](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[-> Setup MoPub](https://github.com/pubnative/pubnative-lite-ios-sdk/wiki/Setup-MoPub)**