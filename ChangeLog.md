# Plug-And-Trust Mini Package Change Log

## v04.07.04.41

- Migrated SE05x Matter MCU demos to mbedTLS 4.x.
- RT1060 I2C interface file (`hostlib\hostLib\platform\rt\rt1060\i2c_imxrt.c`) updated to ignore the FIFO errors.

## Branched out from matter_1_6_se05x_psa

## v04.07.04.19

- Bug fix - Fix for SCP03 response MAC verification skipped for short responses
- Bug fix - S-frame decoder TLV lengths checks added

## v04.07.04.17

- Additional 2ms delay added for Zephyr I2C write.

## v04.07.04.15

- APDU added for PAKE refresh - :func:`Se05x_API_PAKERefreshPrecomp`.
- Corrected pake mode enumeration name from `kSE05x_SPAKE2PLUS_P256_SHA256_HKDF_HMAC` to `kSE05x_SPAKE2PLUS_P256_SHA256_HKDF_HMAC_v02`.
- Fixes for static analysis findings.
- Version check removed for matter APDUs in file - `hostlib\hostLib\se05x_03_xx_xx\se05x_matter_APDU_impl.h`

## v04.07.04.13

- Fixes for static analysis findings.
- Bug fix - `se05x_get_passcode`, `se05x_dev_attest_key_prov` and `se051h_nfc_comm_prov` examples updated for secure session in Zephyr build.

## v04.07.04.11

- `se05x_get_passcode`, `se05x_dev_attest_key_prov` and `se051h_nfc_comm_prov` examples updated for secure session in Zephyr build.

## v04.07.04.09

- `se05x_get_passcode`, `se05x_dev_attest_key_prov` and `se051h_nfc_comm_prov` examples updated for Zephyr build.

## v04.07.04.07

- `se05x_get_passcode` and `se05x_dev_attest_key_prov` examples build fix for PSA.
- `SSS_USE_MBEDTLS_PSA_APIS` define added for feature files of MbedTLS 2.x

## v04.07.04.05

- SSS APIs of MbedTLS are extended to support with PSA APIs
- Names of structures, API names from `sss/inc/fsl_sss_api.h` file and some and enumeration values are changed to co-exist with secure enclave files.
  - sss_object_t changed to se_sss_object_t.
  - sss_symmetric_t changed to se_sss_symmetric_t.
  - sss_digest_t changed to se_sss_digest_t.
  - sss_mac_t changed to se_sss_mac_t.
  - sss_asymmetric_t changed se_sss_asymmetric_t.
  - sss_tunnel_t changed to se_sss_tunnel_t.
  - sss_derive_key_t changed to se_sss_derive_key_t.
  - All APIs from `sss/inc/fsl_sss_api.h` are prefixed with `se_`.
  - Names in enumeration `se_sss_cipher_type_t` are changed.
  - Values of sss_mode_t are changed.

## v04.07.04.04

- NFC commissioning Provision example - Do reset option (Deleting all objects) updated to delete descriptor cluster with end point.
- NFC commissioning Provision example - New options added (--doreset-cryptoobjects to delete all crypto objects in SE05x)

## v04.07.04.03

- Command line options for T4T applet access control commands added
- SE051Hv2 board support (Enable pin and NFC comm complete GPIO notification)
- T4T functions disabled for secure session

## v04.07.04.02

- PCSC support added for cmake build of examples
- NFC commissioning Provision example - New options added (--provision_verifiers, --delete_key, --do_readidlist)
- NFC commissioning Provision example - Crypto object is not deleted in provision example. A new crypto object is created only if not present.

## v04.07.04.01

- SE05x integration in Matter with Zephyr OS
- EC Key session enabled for RW612 and RT1060 EVKC

## 24-04-2026

- Back off delay issue in T=1oI2C is fixed for RT1060 platform

## Integration with 1.6.1 RC2.0

- Provision example updated to provision raw data to T4T applet. Refer `se051h_nfc_comm_prov\readme.md`
- Additional kconfig compile time options are added for matter examples for ease of use
- Support for Windows (VCOM interface) is extended for matter examples.
- :func:`Se05x_T4T_API_ReadBinary` and :func:`Se05x_T4T_API_UpdateBinary` are extended to support data greater than 256 bytes.

## Integration with 1.6.1 RC1.3

- Provision example updated for W72
- New APDUs to create object with 6 byte ID
- Provision example updated with descriptor cluster for end point 1

## Integration with 1.6.1 RC1.2

- Provision examples updated for 1.6.1 RC1.2
- Provision example on Linux can take device attestation key and certificate files as input argument
- SMCOM layer updated with VCOM support (for provisioning from Linux machines),

## Release v04.07.04_EAR4

- Provision example updated for 8.20 applet
  - w0 and L values are referenced using key id in PBKDF parameter binary file
  - Iteration count value is updated in PBKDF parameter binary file
  - Cluster values are updated for 8.20 applet
  - New PAKE crypto object is created for NFC commissioning

## Release v04.07.04

- MATTER Integration
  - Provision examples updated with applet session support.
  - Network interface option is made mandatory for provision examples.
  - NFC commissioning complete GPIO notification implementation added for frdm i.mx9, RT1060 EVKB and RW612.

## Release v04.07.00

- Platform SCP03 support extended for AES-256 (32 byte) keys.

- SSS APIs are updated to support Mbed TLS 3.x

- T=1oI2C Stack updated to remove the endianness dependent code.

- se05x_apis.h is renamed to se05x_reset_apis.h (file path - simw-top/hostlib/hostLib/platform/inc).

- New compile time option `SE_RESET_LOGIC` is added to select the reset logic for SE051/SE052.

- se05x_ic_reset API updated to receive applet version as input parameter. This is used to decide the reset logic for SE051 and SE052.
  (file path - hostlib/hostLib/platform/inc/se05x_reset_apis.h)

- Fixes for memory leaks (emsa_decode_and_compare function).

- Fixes for static analysis findings.


## Release v04.05.03

- IMPORTANT: Package License changed to BSD-3 from Apache-2. Please refer and accept the LICENSE.txt at the root folder before using the software.

- Fixes for static analysis findings


## Release v04.05.01

- SE052 secure element support added.

- Deep power down (T1oI2C command) API added for SE052 - :func:`phNxpEse_deepPwrDown`.

- I2C Wrapper for Linux/RT1060/RT1170 : I2C read back-of-delay extended to additional platforms including Linux.
This leads to consistent timeout of appr 20 seconds across all platforms when there is no response from secure element.

- T=1oI2C : During session open, added logic in T=1oI2C to wait till previous transaction is complete (by sending WTX response to up to 40 WTX requests).
This helps in case the previous transaction was not completed or middleware was re-started.

- I2C Wrapper for RT1060/RT1170 : Add workaround to send I2C Master stop if NAK received in I2C driver (:file:`simw-top/hostlib/hostLib/platform/ksdk/i2c_imxrt.c`)

- NVM write warning log messages are added in SE05x APDU APIs. (in release v04.05.00).

## Release v04.05.00

- Appler version `06_00` removed from `PTMW_SE05X_Ver`

- Private key (ECC and RSA) create disabled at SE05x APDU layer

- BN Curve and ECDAA APIs removed.

- Thread safety when using SCP03 in SSS layer. (Disabled by default. To enable, uncomment `//#define SSS_USE_SCP03_THREAD_SAFETY` in fsl_sss_se05x_apis.c)

- Issue of polices passed to the SSS API being modified - is Fixed.

- Fixes for compilation warnings and static analysis findings.

- Input pointers are updated with const qualifiers for asymmetric_sign APIs
(:cpp:type:`sss_se05x_asymmetric_sign_digest`, :cpp:type:`sss_se05x_asymmetric_sign`, :cpp:type:`sss_se05x_asymmetric_verify_digest`,
:cpp:type:`sss_se05x_asymmetric_verify`, :cpp:type:`sss_asymmetric_sign_digest`, :cpp:type:`sss_asymmetric_verify_digest`)

- New APDUs for RSA sign and verify with salt length added - :cpp:func:`Se05x_API_RSASign_WithSalt` and :cpp:func:`Se05x_API_RSAVerify_WithSalt`.

- Bug fix : failing phNxpEse_chipReset does not return failure

- phNxpEse_open memory leak fix

- APDU throughput error code (SM_ERR_APDU_THROUGHPUT) added in smStatus_t.

- APDU throughput error code (kStatus_SSS_ApduThroughputError) added in sss_status_t. SSS APIs are updated return new throughput error code.


## Release v04.04.00

- Fixes for compilation warnings and static analysis findings.

- Feature configurations via cmake​. Refer readme for more details.

- Memory leak fixes in SSS OpenSSL APIs.

- T1OI2C read retry ON I2C_FAILED error. Also retry count is increased.

- added optional workaround for SE050A/B/C/F for I2C communication. Enabled via define T1OI2C_SEND_SHORT_APDU.

- Mbedtls ALT files and Mbedtls client server example removed.


## Release v04.03.01

**Important Security Updates**

- Added security fixes on 24 Feb 2023 to prevent buffer overflow on the T=IoI2C stack. It is important to use the updated "hostlib\hostLib\libCommon\smCom\T1oI2C\” and smCom module.

## Release v04.03.00

- OpenSSL 3.0 support in SSS OpenSSL layer. Added OpenSSL version selection (1.1 and 3.0) in feature file.

- API :cpp:func:`Se05x_API_ECDAASign`  marked as deprecated. This will be removed in next release.

- Cipher type :cpp:enumerator:`kSSS_CipherType_EC_BARRETO_NAEHRIG` marked as deprecated. This will be removed in next release.

- enum ``SE05x_ECDAASignatureAlgo_t`` marked as deprecated. This will be removed in next release.

- Private key generation marked as deprecated for :cpp:func:`Se05x_API_WriteECKey` and :cpp:func:`Se05x_API_WriteRSAKey`. This will be removed in next release.

- T4T APDUs added in hostlib

- :cpp:func:`sss_se05x_asymmetric_sign_digest` implementation changed to use digest from host crypto for RSA sign / verify. Please enable one of host crypto (`SSS_HAVE_HOSTCRYPTO_OPENSSL` or `SSS_HAVE_HOSTCRYPTO_MBEDTLS` in fsl_sss_ftr.h) and required build changes to use the RSA sign / verify feature.

- Added a check to prevent a potential buffer overflow issue in T=1OI2C stack


## Release v04.02.00

- SE050E applet support added. Default applet in feature file 'fsl_sss_ftr.h' changed to SE050E.

- Extended :cpp:enumerator:`smStatus_t` with new error codes.

- Updated behaviour of :cpp:func:`sss_se05x_key_object_get_handle` to return
  a success and print warning if it is unable to read attributes but the object exists so
  that other operations (like deleting) can proceed if they don't depend
  on object attributes.

- Updated OEF specific SCP keys handling. Added flags to enable OEF specific SCP03 keys in fsl_sss_ftr.h file.

- SE051-H applet support added (Provides PAKE support).

- Bug fix : Memory leak fix on open session with wrong keys.


## Release v04.01.01

- Policy changes for 7.x applet  (Also refer - :ref:`sss_policies`)
    - Below policies removed from :cpp:type:`sss_policy_sym_key_u` for applet version 7.x.
        - Allow key derivation policy (``can_KD``)
        - Allow to write the object policy (``can_Write``)
        - Allow to (re)generate policy (``can_Gen``)
    - Below policies are added for :cpp:type:`sss_policy_sym_key_u` for applet version 7.x.
        - Allow TLS PRF key derivation (``can_TLS_KDF``)
        - Allow TLS PMS key derivation (``can_TLS_PMS_KD``)
        - Allow HKDF (``can_HKDF``)
        - Allow PBKDF (``can_PBKDF``)
        - Allow Desfire key derivation (``can_Desfire_KD``)
        - Forbid External iv (``forbid_external_iv``)
        - Allow usage as hmac pepper (``can_usage_hmac_pepper``)
    - Below policies removed from :cpp:type:`sss_policy_asym_key_u` for applet version 7.x.
        - Allow to read the object policy (``can_Read``)
        - Allow to write the object policy (``can_Write``)
        - Allow key derivation policy (``can_KD``)
        - Allow key wrapping policy (``can_Wrap``)
    - Below policies are added for :cpp:type:`sss_policy_common_u` for applet version 7.x.
        - Allow to read the object policy (``can_Read``)
        - Allow to write the object policy (``can_Write``)
    - Added new policy - ``ALLOW_DESFIRE_CHANGEKEY``, :cpp:type:`sss_policy_desfire_changekey_authId_value_u`
    - Added new policy - ``ALLOW_DERIVED_INPUT``, :cpp:type:`sss_policy_key_drv_master_keyid_value_u`
    - **can_Read** and **can_Write** polices are moved from symmetric and asymmetric object policy to common policy in applet 7.x. **PLEASE UPDATE THE APPLICATIONS ACCORDINGLY**.

- New attestation scheme for applet 7.x
    - Updated API :cpp:func:`Se05x_API_TriggerSelfTest_W_Attst` for applet version 7.x.
    - Updated API :cpp:func:`Se05x_i2c_master_attst_txn` for applet version 7.x.
    - Updated API :cpp:func:`sss_se05x_key_store_get_key_attst` for applet version 7.x.

- New API added for PBKDF2 support: :cpp:func:`Se05x_API_PBKDF2_extended`. Supports optional salt
  object id and optional derived object id.

- New mode :cpp:enumerator:`kMode_SSS_Mac_Validate` added to support MAC validation feature in
  :cpp:func:`sss_mac_one_go` and ``sss_mac_*`` multistep APIs.

- New API added for ECDH calulation with option to select ECDH algorithm:
  :cpp:func:`Se05x_API_ECDHGenerateSharedSecret_InObject_extended`. ECDH algorithms
  supported - ``EC_SVDP_DH`` and ``EC_SVDP_DH_PLAIN``.

- New API added :cpp:func:`sss_cipher_one_go_v2` with different parameters for source
  and destination lengths to support ISO/IEC 9797-M2 padding.

- Internal IV generation supported added for AES CTR, AES CCM, AES GCM modes:
  :cpp:enumerator:`kAlgorithm_SSS_AES_GCM_INT_IV`,
  :cpp:enumerator:`kAlgorithm_SSS_AES_CTR_INT_IV`,
  :cpp:enumerator:`kAlgorithm_SSS_AES_CCM_INT_IV`.

- New MAC algorithm - :cpp:enumerator:`kAlgorithm_SSS_DES_CMAC8` supported.

- New api :cpp:func:`Se05x_API_ECPointMultiply_InputObj` added.

- New api :cpp:func:`Se05x_API_WriteSymmKey_Ver_extended` added to set key with minimun tag length for AEAD operations

- Removed all deprecated defines starting with ``With`` and replaced with ``SSS_HAVE_``

- ECKey authentication is updated to read SE.ECKA public key with attestation using
  :cpp:func:`Se05x_API_ReadObject_W_Attst_V2` or :cpp:func:`Se05x_API_ReadObject_W_Attst` (based on applet version)
  instead of GetData APDU. To authenicate the public key read with attestation, signature verification is performed
  on the data received from SE. See details of :cpp:func:`Se05x_API_ReadObject_W_Attst_V2` / :cpp:func:`Se05x_API_ReadObject_W_Attst`.

- sss_se05x_cipher_update() and sss_se05x_aead_update() APIs modified to use input buffer directly.

- Bugfix: Write of large binary files with policy fails on applet 3.x.


## Release v03.03.00

- sss_openssl_cipher_one_go() api modified to use EVP calls for AES (ECB, CBC, CTR)

- sss_se05x_cipher_update() api modified to use block size of 256 to enhance performance.


## Release v03.01.00

- Extended kSSS_KeyPart_Default for other objectType.

  - Earlier: Object type ``kSSS_KeyPart_Default`` is used for Binary Files,
    Certificates, Symmetric Keys, PCR and HMAC-key.

  - Now: UserID and Counter are added for ``kSSS_KeyPart_Default``.
    This means objectType of UserID and Counter will be ``kSSS_KeyPart_Default`` after
    calling :cpp:type:`sss_key_object_get_handle`.
    Comment for enum ``sss_key_part_t`` is updated accordingly.

- Added new API :cpp:func:`Se05x_API_WritePCR_WithType` with support to
  write transient PCR objects also.

- Deprecated API :cpp:func:`Se05x_API_WritePCR`. Added macro :c:macro:`ENABLE_DEPRECATED_API_WritePCR`
  to enable compilation of deprecated API :cpp:func:`Se05x_API_WritePCR`.
  Support will be removed by Q1 2022.

- Bugfix - Handling of result tag in case of failure in :cpp:func:`Se05x_API_AeadOneShot`,
  :cpp:func:`Se05x_API_AeadFinal` and
  :cpp:func:`Se05x_API_AeadCCMFinal`

- Bugfix - KVN12 key can be used for PlatformSCP authentication now in SE051.

- SE05x APDU - Response length set to 0 in error condition - :cpp:func:`tlvGet_u8buf`.

- Created separate library (``mwlog``) for logging framework. See :numref:`stack-logging`
  :ref:`stack-logging`

- Order of log level reversed. Current log level is - ``{"ERROR", "WARN ", "INFO ", "DEBUG"}``.

- Mbedtls ALT is extended with ECDSA verify operation using ``MBEDTLS_ECDSA_VERIFY_ALT`` define. (Disabled by default).
  Using this all EC public key verify operations can be performed using SE05x.

- Changed files under BSD3 License with NXP Copyright to Apache2 License.

- Changed files under Proprietary license to Apache 2 License.


## Release v03.00.06

- smCom_Init: return type is now *U16* instead of *void*. Return value indicates success/failure to create mutex/semophore.

- The enumerated type **SE05x_EDSignatureAlgo_t** contained a value **kSE05x_EDSignatureAlgo_ED25519PH_SHA_512**.
  The mnemonic name of the value was misleading as it actually corresponded to the `Pure EDDSA algorithm` not the
  `Prehashed (PH) EDDSA algorithm`. This has now been corrected. **This will require corresponding update in the application code.**

  - EDDSA signature algorithm enumerated value **kSE05x_EDSignatureAlgo_ED25519PH_SHA_512** is changed into **kSE05x_EDSignatureAlgo_ED25519PURE_SHA_512**.

  - EDDSA attestation algorithm enumerated value **kSE05x_AttestationAlgo_ED25519PH_SHA_512** is changed into as **kSE05x_AttestationAlgo_ED25519PURE_SHA_512**.

- Fixed typo in example code API: ex_sss_kestore_and_object_init() is now ex_sss_key_store_and_object_init()

- Added support for SE051 type

- Extended SE051 specific APDU command and response buffer size to match SE051's capabilities.

- SSS API blocks SHA512 attestation, signing and verification for RSA512 key

- Bug Fix : Fix for attestation read of symmetric objects which have no read policy.

- Added Platform SCP03 keys for SE051 (Variant A2 and C2).


## Release v03.00.02

- T1oI2C:

  - Fixed: potential null pointer dereference

  - Fixed: RSYNC _ + CRC error results in saving response to uninitialised buffer.

- ``hostlib/hostLib/platform/linux/i2c_a7.c``: A call to `axI2CTerm()` now closes the I2C file descriptor associated with the
  I2C communication channel.


## Release v03.00.00

- Initial commit

- Plug & Trust middleware to use secure element SE050
