## CUID Setting

CUID is a unique user identifier set by the app owner.<br>
Pass your CUID to Bidmad for better data accuracy and targeting.

-------

### Precautions when sending CUID

To protect the privacy of app users, configure CUIDs to exclude information that can directly identify users.<br>
You must not include email address, name, phone number, or Social Security number.

Also, it is recommended to use hashing of SHA256 or higher when configuring the CUID to be sent to Bidmad.

-------

### Development

Configure the CUID before calling the load function and set it through the setCUID function.<br>
setCUID is provided in each ad type class. For details, check [Reference](https://github.com/bidmad/Bidmad-Cocos2dx/blob/master/README-EN.md#4-Plugin-Function).

- Example

```cpp
  RewardInterface* ri = new RewardInterface("YOUR ZONE ID");

  unsigned char digest[SHA256_DIGEST_LENGTH];
  char string[] = "CUIDTEXT";

  SHA256((unsigned char*)&string, strlen(string), (unsigned char*)&digest);

  char mdString[SHA256_DIGEST_LENGTH*2+1];

  for(int i = 0; i < SHA256_DIGEST_LENGTH; i++) {
    sprintf(&mdString[i * 2], "%02x", (unsigned int) digest[i]);
  }

  ri->setCUID(mdString);

  ri->load();
```