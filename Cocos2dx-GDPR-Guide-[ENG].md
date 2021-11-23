# Requesting Consent from European Users(GDPR)

Interface for GDPR (EU General Data Protection Regulation) provided by AdNetwork SDK linked with Bidmad is provided.<br>
As there are different interfaces depending on the Ad Network, Bidmad provide a total of two interfaces, so please use the interface that suits your network.<br>

*Some networks do not provide the GDPR Interface, so please inquire before applying the GDPR.

------

### Google GDPR Interface

Google sets up a user consent pop-up through the Funding Choices platform and exposes it to users through the UMP SDK.<br>
Google GDPR Interface is a wrapper interface for UMP SDK provided by Google (Admob / Admanager).<br>
If you applied Google GDPR through UMP SDK before Bidmad, you don't need to change to the interface provided by Bidmad.<br>

After creating the user consent pop-up form in Funding Choices, follow the instructions below to request the user consent.

#### Initial Setting
```cpp
#include "bidmad/GoogleGDPRInterface.h"

GoogleGDPRInterface* gdpri;
...
gdpri = new GoogleGDPRInterface();
gdpri->setOnConsentInfoUpdateSuccessCallback(onConsentInfoUpdateSuccessCallback);
gdpri->setOnConsentInfoUpdateFailureCallback(onConsentInfoUpdateFailureCallback);
gdpri->setOnConsentFormLoadSuccessCallback(onConsentFormLoadSuccessCallback);
gdpri->setOnConsentFormLoadFailureCallback(onConsentFormLoadFailureCallback);
gdpri->setOnConsentFormDismissedCallback(onConsentFormDismissedCallback);
```

#### Google GDPR goes through the following steps
    1. Request a consent popup to Google GDPR SDK.
    2. Request to load the consent popup.
    3. Check if GDPR consent is necessary and display the consent popup form to user.
    4. Receive the results from consent popup form.

#### 1. Request Consent Popup
```cpp
gdpri->requestConsentInfoUpdate();
```

#### 2. Request to Load Consent Popup Form
```cpp
// 1. a callback that you will be receiving after the consent request is done
void onConsentInfoUpdateSuccessCallback (){
    CCLOG("BidmadPlugin onConsentInfoUpdateSuccessCallback");
    // 2. Check if the consent form is loadable
    if(gdpri->isConsentFormAvailable()){
        // 3. Load the consent form
        gdpri->loadForm();
    }
}
```

#### 3. Check if GDPR Consent is necessary and display the Consent form
```cpp
// 1. a callback that you will be receiving after the consent form is loaded
void onConsentFormLoadSuccessCallback (){
    CCLOG("BidmadPlugin onConsentFormLoadSuccessCallback");
    // 2. Check if the GDPR Consent is necessary (required state)
    if (gdpri->getConsentStatus() == 1) {
        // 3. Because consent is required, we need to show the consent form. 
        gdpri->showForm();
        CCLOG("ConsentStatusRequired");

    // Consent Request has not been made
    } else if (gdpri->getConsentStatus() == 0) {
        CCLOG("ConsentStatusUnknown");

    // GDPR consent is not necessary
    } else if (gdpri->getConsentStatus() == 2) {
        CCLOG("ConsentStatusNotRequired");

    // Already received a consent status from user
    } else if (gdpri->getConsentStatus() == 3) {
        CCLOG("ConsentStatusObtained");
    }
}
```

#### 4. Confirm that the consent pop-up form is closed
```cpp
// A callback to notify that the Form is closed after the user has finished interacting with it.
void onConsentFormDismissedCallback (char* msg){
    CCLOG("BidmadPlugin onConsentFormDismissedCallback : %s",msg);
}
```

#### Request and Form Loading Failure Callback

```cpp
// Consent Popup Request Failure
void onConsentInfoUpdateFailureCallback (char* msg){
    CCLOG("BidmadPlugin onConsentInfoUpdateFailureCallback : %s",msg);
}
// Consent Popup Form Loading Failure
void onConsentFormLoadFailureCallback (char* msg){
    CCLOG("BidmadPlugin onConsentFormLoadFailureCallback : %s",msg);
}
```

#### Initial Debugging and Test Setting 
1. Once you are done with all the settings above, please request consent form Google GDPR 
2. And you will be seeing the following log on the Xcode console.
```cpp
iOS: <UMP SDK> To enable debug mode for this device, set: UMPDebugSettings.testDeviceIdentifiers = @[ @"Test Device Unique ID" ];
AOS: UserMessagingPlatform: Use new ConsentDebugSettings.Builder().addTestDeviceHashedId("Test-Device-Hashed-ID") to set this as a debug device.
```
3. Insert the Test Device Unique ID or Test-Device-Hashed-ID to the following code and include the code in your initial settings explained above. <br>

· void setDebug(string testDeviceId, bool isEEA)
```cpp
gdprGoogle.setDebug("Test Device Unique ID", true);
```

-----

### GDPR Interface

This is an interface to the GDPR provided by other ad networks excluding Google (Admob / Admanager).<br>
In other ad networks, the interface is configured to deliver the value of the user consent result (agree / disagree) to the SDK when requesting an advertisement.<br>
The GDPR Interface provided by Bidmad delivers the result of user consent to each Ad Network's SDK.

GDPR Interface needs to develop a separate pop-up to receive user consent, and call the GDPR Interface according to the pop-up result.<br>
*If the Google GDPR Interface is not available, please use that interface.

#### GDPR Consent Status and Europe Area Setting <br>
· static void setGdprConsent(bool consent, bool useArea)
```cpp
CommonInterface::setGdprConsent(true, true);
```

#### Getting GDPR Setting Value <br>
· static int getGdprConsent(bool useArea)
```cpp
int consentResult = CommonInterface::getGdprConsent();
```

#### GDPR Setting Values (Int)
```cpp
YES = 1,
No = 0,
UNKNOWN = -1,
UNUSE = -2
```
