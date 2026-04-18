<img width="1536" height="1024" alt="e4ed754c-916e-4be8-b07a-e494e40243cc" src="https://github.com/user-attachments/assets/305c564e-d41c-49a4-9d5d-30adeef036eb" />


**1. SYSTEM ARCHITECTURE (SEQUENCE DIAGRAM)**

<img width="1200" height="800" alt="f6XXv0kw4BcnMbJ7hW_NCcFkvGtkyraHmnGkDw3gbbcCaf64keSfA0I92sPqbjhBf-WxMU9kNq6vtP7oYFj6k29efhtWvEkIzNjDV0WyyFTqVDbHcPCSPtU8J_Xrh8sDMdpdoMqLKAf9b_vfhEwr4DQs0kcPyxbzypwyiaLfK22KRb5lHXzQmIRRK6Bsgicn" src="https://github.com/user-attachments/assets/d886ec3c-e2fa-4963-a243-ce84f4e50298" />
<img width="1024" height="732" alt="Jnmm7c3-3J0n4Bc2AwU_wMKjJitUnYPnm3yAdpD7GBCPONh16Ag2g3ih5OW36XxC9ghtRV8YJwkYDPxLMw2NHoxDb_ajRJ54BC8UnmJ7jcVr_RPVeTMp9gfMOKWTqtfr6r0TRYTCdgrQf1pBI4Mw7dJlI1cgZUAHVwckOBx3Alu5HDHEw2aG7sx0fJfz8Fsd" src="https://github.com/user-attachments/assets/d6d75cb1-2018-47ea-bbcf-8b221be27a21" />
<img width="2000" height="1053" alt="R9_Y1iZOUVJoj0CiCD46UpwNjpPGKdFDbmqNSUPAX4IwsVGZMcALq7h9UqVEjrNogZMzK055lH0yokGI3xcbNGtdPxEymnU7N1gWBVwMCAu9uBsWKhdkITqFYey8DXSe0qv4-WulxZ6_Tj4dRQ_GIwZdxYiqmA-V6iFz4v6glHgeAU3tWBJ3yWsrsswt_EiA" src="https://github.com/user-attachments/assets/96e4af6c-4e99-49d3-8921-b9615ebc2e18" />


This diagram represents the overall architecture of the payment gateway system. 
The client sends requests to the API controller, which processes them through the service layer. 
Fraud detection and rate limiting modules validate the request before updating user balances and storing transactions in the database.
Optional Redis integration enables distributed rate limiting for scalability.



**2. PAYMENT FLOW (SEQUENCE DIAGRAM)**
<img width="798" height="386" alt="7sTSkco33_VJhstc3zwSOqkJD1COY_XGjm2NcCkZJz46vvC9ShKuWSvObmG5xGOWtmSqPvO-VLM7kkhYHHQH-tx2a0UJi7LldPhnYIWsCLjqAB8p7kt7EchUbf3i5i2BFXYPCdhdoQHC2virDBa3Z_bNmhs2ZH_ItmteScA0cnOxXWK2BS5zAuYPH6OH9Iz0" src="https://github.com/user-attachments/assets/fb4406f8-6aef-4824-bfe3-efcd28ae380f" />
<img width="1000" height="470" alt="WADoRozk2ZuOAGpEVo7rkRSJJz-dGFN9sCo23D_-G02NLvUiuqbbcUF0Lz_aJcdGrL1r9p_fVnJ0ByH1oJyFRWm-uLcxJfjgZk8-LE3zlnteM_HasBpiSGYINWJiUt_RGjXwOMqaR3lLX4F9OF8qOHFmOzMJF1_vVvgfYCEFRV9R3JKhmD_LxgSShqEYkZaG" src="https://github.com/user-attachments/assets/7d1b5a1d-fe9c-4c18-98e5-6e1f6c6fc831" />


###  Payment Processing Flow

This sequence diagram shows how a payment request flows through the system. 
The request is validated for balance, fraud rules, and rate limits before processing. 
Successful transactions update the database and return confirmation to the user.

**3. RATE LIMITER (TOKEN BUCKET)**
<img width="1024" height="1024" alt="EdNRvTDpxlQ3Br0IZqshVbhdD1opes-pGGWXa-Tsbc1ZGfQtMRXAVxPHTIlCkNYWni7arW5Bpv4KNX28ELGtX-Z_5PbWUCKk3CHx_D9-wyX32MsNSNo8AOED3RoJJNW4C1OTwbjFabQSD0rpFlpjoHARRIt32mKAzZc4kuSVTGSb0QiKhZGr1AOJ3c8ji52Q" src="https://github.com/user-attachments/assets/6630dfef-208f-4d87-9e57-5b2e0b73d7a9" />
<img width="1878" height="1571" alt="xkEbKG3MQ4dZ_6dPQA0C0jR9lfUfztYopQpz4lSMzUxexyOB3q32N5Q2GWAD-GSq7jTi9V-G-aIV9k_bFQsVFuUd-MXVsWBynG_tvDxFw0-YJQ7anUSk3_HPog-9IMn5T8DZRoyIJe6UmM2huPkxViKIiI6nnjaxFWSkUGhzzfO29wJ80zm6j_DNLjRbaMto" src="https://github.com/user-attachments/assets/06f4c805-d431-4eb9-922a-de968f5332a3" />


###  Rate Limiting (Token Bucket)

The Token Bucket algorithm controls the rate of incoming requests. 
Each request consumes a token, and tokens are refilled at a fixed rate. 
If no tokens are available, the request is rejected to prevent system overload.

**4. FRAUD DETECTION FLOW**
<img width="1024" height="1024" alt="A1_vvd5kp5I3bmcOkgPaOiUvVxEOp4ELT9DhL9gxG4J9nDuMuohWXG0bzxxna2F2uGDsOibeRSZ9NUDhAuTF3y5lv9E__oNabe5-LkAFdmAhoqjfLK5qcuhpir23UBqZQ43kSF_XDNCSYxMMRzDQFUmI6_5o47g8BF-TT1Jp75j29MrwFJHWtMHDL56ppxR5" src="https://github.com/user-attachments/assets/1c9dde29-7ab2-447a-9f90-0b3847f5ea95" />
<img width="2048" height="1152" alt="hM2gb7UnmvmmxMDNAXkHZQMQ0wuG3-q_S5mziC5Uqh51UrzUk74tv3fKUYBFQXf0VEiZYuPAMo6kecI-rG6RUE1CLDacTLVxM9HcePG9K9fdPF3oCvGto390pI-43N_CaAXryd1gOLVEwHZcgFZasv-S_Smf52_aPVNiS4Vygd-iP9YY9IOeqCdszVS_Y6ov" src="https://github.com/user-attachments/assets/24210bfb-e25c-42de-a1bb-c3d024cfd706" />
<img width="1400" height="933" alt="Bdweovk4pWGGHWRqZU-pylnXOUu3rr5MAgNwyDfEjk3tHImLR7nqczWfPQHauA-xgGoJ0MFa5ld7HepwmXQ8dwf-KCmbxiApCJTr3G028YyDS5ehXrbHNnm67WbJS9NY18GBgtPZCUtjW2HqZLfiPuQJwutz4ryasjcNAYlFFeWjnKIiHVBB8tmRkD4PvXD3" src="https://github.com/user-attachments/assets/5c17cc51-53fd-44c5-b866-a6e6b8e90ee6" />

### 🚨 Fraud Detection Logic

This flow illustrates how transactions are evaluated for fraud. 
Rules such as high transaction amount, unusual request patterns, and excessive frequency are applied. 
Suspicious transactions are blocked before processing.

**5. CONCURRENCY HANDLING**
<img width="561" height="391" alt="4ytukEqZNMHB5JCoCknZJ0c9zOFsuHnEk2-xalZHyvbjlJBZPAq8ePMNVdM9z19PTa4FuAAB4BZJTuSHAeq3obBH2ITZK7b9eLCup0c37rFX8AnTiU0O4qH6DLG5jio4m9HOtNK0oyO3ApPt5pxBcL-hsbgAYkdSmwD1_5Z3FDGTNS0x08ufL0iVnMlJLpTB" src="https://github.com/user-attachments/assets/63b8cd94-b902-406d-a0a8-fedff6281e62" />
<img width="1080" height="756" alt="XT9EuK0-Wd9x-NWnOhH2GMnWk9qhboxCEDQCKhgxPnXv4aVzjYse4h-0zgz2CYOzhp4njrfhrTESxwdcN4lNj1uTEUOrHMdeE2R9ZHwfnb9cv4y79mYZ4OgD2enjw5K-g7llmdXtFN4ykYlI12mZOx-ot8mzV8-hHDy4szBGEbiP49aRoPVoxvTjuvyodUtu" src="https://github.com/user-attachments/assets/06c964c6-e9c7-4da2-aa7a-2d30812696d0" />
<img width="1400" height="764" alt="BPV3Y6J0vjhmnMw_hniAfxInTFk-RsXVWb_n-NBapVR43bsAKYOW-dZFAqOofm6_xPAt7tBJ47BEXgYKyWWq1Kl26V07SPa8oFqBPV5yhdISn8OU4Agep0W7xlqxJVanto0OHym0F7gQvqjfJRrZj2MUigtpkAcrSy7PdAYda0tpvqm9DZvJp7OopVop3S-t" src="https://github.com/user-attachments/assets/81b54dd7-60d9-4d76-ad9f-113f170072ae" />


The system handles multiple concurrent requests using thread-safe structures like ConcurrentHashMap and synchronized methods. 
This ensures data consistency and prevents race conditions during simultaneous transactions.



