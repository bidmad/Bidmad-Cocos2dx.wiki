# 유럽사용자 동의 요청(GDPR)

Bidmad와 연동된 AdNetwork SDK에서 제공하는 GDPR(EU 온라인 개인정보보호지침 및 개인정보 보호법)에 대한 Interface를 제공하고 있습니다.<br>
Ad Network에 따라 인터페이스가 상이한 부분이 있어 총 두 가지 Interface를 제공하고 있으므로 사용하시는 네트워크에 맞는 Interface를 사용 바랍니다.<br>

*일부 네트워크의 경우 GDPR Interface를 제공하지 않는 경우가 있으므로 GDPR 적용 전에 문의를 부탁 드립니다.

------

### Google GDPR Interface

Google에서는 동의 관리 솔루션으로 User Messaging Platform을 제공하고 있으며, 이 솔루션을 통해 사용자 동의 팝업을 설정하고 사용자에게 동의를 받아 관리할 수 있습니다.<br>
Bidmad에서 제공하는 Google GDPR Interface는 UMP SDK에 대한 Wrapper Interface 입니다.<br>
Bidmad 이전에 UMP SDK를 통해 Google GDPR을 적용하였다면, Bidmad에서 제공하는 Interface로 변경하여 작업을 하지 않아도 괜찮습니다.<br>

Admob 대시보드 [개인정보보호 및 메시지] > [동의 관리 솔루션 - 유렵 규졍]에서 GDPR 동의 팝업 양식 생성 후 아래 사용법에 따라 사용자 동의 요청을 수행하세요.

#### 초기 세팅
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

#### Google GDPR은 다음과 같은 스텝을 거칩니다.
    1. Google GDPR SDK에게 동의 팝업을 요청합니다.
    2. 동의 팝업 폼 로드를 요청합니다.
    3. GDPR 동의가 필요한지에 대해 확인하고 동의 팝업 폼을 사용자에게 보여줍니다.
    4. 동의 팝업 폼의 결과를 받습니다.

#### 1. 동의 팝업 요청
```cpp
gdpri->requestConsentInfoUpdate();
```

#### 2. 동의 팝업 폼 로드 요청
```cpp
// 1. 동의 요청이 완료된 이후 들어오는 콜백.
void onConsentInfoUpdateSuccessCallback (){
    CCLOG("BidmadPlugin onConsentInfoUpdateSuccessCallback");
    // 2. 동의 팝업 로드 가능 여부를 확인합니다.
    if(gdpri->isConsentFormAvailable()){
        // 3. 동의 팝업을 로드합니다.
        gdpri->loadForm();
    }
}
```

#### 3. GDPR 동의 필요 여부 확인 및 동의 팝업 폼 디스플레이
```cpp
// 1. 동의 팝업 로드가 완료된 이후 들어오는 콜백.
void onConsentFormLoadSuccessCallback (){
    CCLOG("BidmadPlugin onConsentFormLoadSuccessCallback");
    // 2. 동의가 필요한지에 대한 여부를 확인합니다 (동의가 필요한 상태)
    if (gdpri->getConsentStatus() == 1) {
        // 3. 동의가 필요하기 때문에 동의 팝업을 디스플레이 합니다.
        gdpri->showForm();
        CCLOG("ConsentStatusRequired");

    // 동의 요청이 들어오지 않은 상태입니다.
    } else if (gdpri->getConsentStatus() == 0) {
        CCLOG("ConsentStatusUnknown");

    // GDPR 동의가 필요 없는 상태입니다.
    } else if (gdpri->getConsentStatus() == 2) {
        CCLOG("ConsentStatusNotRequired");
        
    // GDPR 동의를 이미 받은 상태입니다.
    } else if (gdpri->getConsentStatus() == 3) {
        CCLOG("ConsentStatusObtained");
    }
}
```

#### 4. 동의 팝업 폼 닫힘 확인
```cpp
// 사용자와의 상호작용이 끝난 후 Form이 닫혔음을 알리는 콜백.
void onConsentFormDismissedCallback (char* msg){
    CCLOG("BidmadPlugin onConsentFormDismissedCallback : %s",msg);
}
```

#### 요청 및 폼 로드 실패 콜백

```cpp
// 동의 팝업 요청 실패
void onConsentInfoUpdateFailureCallback (char* msg){
    CCLOG("BidmadPlugin onConsentInfoUpdateFailureCallback : %s",msg);
}
// 동의 팝업 폼 로드 실패
void onConsentFormLoadFailureCallback (char* msg){
    CCLOG("BidmadPlugin onConsentFormLoadFailureCallback : %s",msg);
}
```

#### 초기 디버깅 및 테스트 세팅
1. 위 세팅이 모두 완료된 이후,  GDPR for Google 팝업 요청을 실행하십시오
2. 다음과 같은 로그가 콘솔에 기록될 것입니다.
```cpp
iOS: <UMP SDK> To enable debug mode for this device, set: UMPDebugSettings.testDeviceIdentifiers = @[ @"테스트 디바이스 고유 ID" ];
AOS: UserMessagingPlatform: Use new ConsentDebugSettings.Builder().addTestDeviceHashedId("테스트 디바이스 해시 ID") to set this as a debug device.
```
3. 주어진 테스트 디바이스 고유 ID 혹은 테스트 디바이스 해시 ID를 삽입한 다음 코드를 초기 세팅에 포함시키십시오 <br>
· void setDebug(char* testDeviceId, bool isTestEurope)
```cpp
gdpri->setDebug("테스트 디바이스 고유 ID", true);
```

-----

### GDPR Interface

Google(Admob / Admanager)를 제외한 타 Ad Network에서 제공하는 GDPR Interface에 대한 대응 Interface입니다.<br>
타 Ad Network에서는 광고 요청 시 사용자 동의 결과(동의 / 비동의)에 대한 값을 SDK에 전달하도록 Interface가 구성되어 있으며<br>
Bidmad에서 제공하는 GDPR Interface는 사용자 동의 결과를 각 Ad Network의 SDK에 전달하는 역할을 수행합니다.<br>

GDPR Interface는 사용자 동의를 받기 위한 별도 팝업을 개발이 필요하며, 팝업 결과에 따라 GDPR Interface를 호출바랍니다.<br>
*Google GDPR Interface를 사용할 수 없는 경우에 해당 인터페이스를 사용 바랍니다.

#### GDPR 동의 세팅 및 GDPR 유럽 지역 세팅 
· static void setGdprConsent(bool consent, bool useArea)
```cpp
CommonInterface::setGdprConsent(true, true);
```

#### GDPR 세팅 값 가져오기
· static int getGdprConsent(bool useArea)
```cpp
int consentResult = CommonInterface::getGdprConsent();
```

#### GDPR 세팅 값 설명 (int)
```cpp
동의 = 1,
비동의 = 0,
알수없음 = -1,
필요없음 = -2
```
