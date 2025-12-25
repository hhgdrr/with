# with
How to use Java's XPath library in conjunction with XML namespaces?
We want to log the algorithm used to sign XML-formatted SAML responses sent from the IdP. An exemplary response looks like this:
https://vk.com/topic-234873726_54764833
https://vk.com/topic-234873726_54764823
https://vk.com/topic-234873726_54764794
https://vk.com/topic-234873726_54764781
https://vk.com/topic-234873726_54764763
https://vk.com/topic-234873726_54764749
https://vk.com/topic-234873726_54764721
https://vk.com/topic-234873726_54764695
https://vk.com/topic-234873726_54764668
https://vk.com/topic-234873726_54764652
https://vk.com/topic-234873726_54764633
https://vk.com/topic-234873726_54764613
https://vk.com/topic-234873726_54764588
https://vk.com/topic-234873726_54764563
https://vk.com/topic-234873726_54764526
https://vk.com/topic-234873726_54764509
https://vk.com/topic-234873726_54764485
https://vk.com/topic-234873726_54764466
https://vk.com/topic-234873726_54764440
https://vk.com/topic-234873726_54764414
https://vk.com/topic-234873726_54764381
https://vk.com/topic-234873726_54764353
https://vk.com/topic-234873726_54764327
https://vk.com/topic-234873726_54764311
https://vk.com/topic-234873726_54764288
https://vk.com/topic-234873726_54764270
https://vk.com/topic-234873726_54764236
https://vk.com/topic-234873726_54764215
https://vk.com/topic-234873726_54764193
https://vk.com/topic-234873726_54764171
https://vk.com/topic-234873726_54764144
https://vk.com/topic-234873726_54764114
https://vk.com/topic-234873726_54764096
https://vk.com/topic-234873726_54764063
https://vk.com/topic-234873726_54764036
https://vk.com/topic-234873726_54764013
https://vk.com/topic-234873726_54763995
https://vk.com/topic-234873726_54763975
https://vk.com/topic-234873726_54763961
https://vk.com/topic-234873726_54763916
https://vk.com/topic-234873726_54763896
https://vk.com/topic-234873726_54763877
https://vk.com/topic-234873726_54763856
https://vk.com/topic-234873726_54763839
https://vk.com/topic-234873726_54763822
https://vk.com/topic-234873726_54763793
https://vk.com/topic-234873726_54763767
https://vk.com/topic-234873726_54763747
https://vk.com/topic-234873726_54763729
https://vk.com/topic-234873726_54763707
https://vk.com/topic-234873726_54763693
https://vk.com/topic-234873726_54763666
https://vk.com/topic-234873726_54763641
https://vk.com/topic-234873726_54763621
https://vk.com/topic-234873726_54763597
https://vk.com/topic-234873726_54763580
https://vk.com/topic-234873726_54763560
https://vk.com/topic-234873726_54763530
https://vk.com/topic-234873726_54763516
https://vk.com/topic-234873726_54763496
https://vk.com/topic-234873726_54763471
https://vk.com/topic-234873726_54763452
https://vk.com/topic-234873726_54763442
https://vk.com/topic-234873726_54763402
https://vk.com/topic-234873726_54763378
https://vk.com/topic-234873726_54763362
https://vk.com/topic-234873726_54763340
https://vk.com/topic-234873726_54763324
https://vk.com/topic-234873726_54763308
https://vk.com/topic-234873726_54763266
https://vk.com/topic-234873726_54763249
https://vk.com/topic-234873726_54763227
https://vk.com/topic-234873726_54763204
https://vk.com/topic-234873726_54763183
https://vk.com/topic-234873726_54763164
https://vk.com/topic-234873726_54763125
https://vk.com/topic-234873726_54763102
https://vk.com/topic-234873726_54763087
https://vk.com/topic-234873726_54763067
https://vk.com/topic-234873726_54763043
https://vk.com/topic-234873726_54763017
https://vk.com/topic-234873726_54762986
https://vk.com/topic-234873726_54762966
https://vk.com/topic-234873726_54762945
https://vk.com/topic-234873726_54762929
https://vk.com/topic-234873726_54762905
https://vk.com/topic-234873726_54762890
https://vk.com/topic-234873726_54762860
https://vk.com/topic-234873726_54762839
https://vk.com/topic-234873726_54762821
https://vk.com/topic-234873726_54762799
https://vk.com/topic-234873726_54762778
https://vk.com/topic-234873726_54762760
https://vk.com/topic-234873726_54762728
https://vk.com/topic-234873726_54762705
https://vk.com/topic-234873726_54762688
https://vk.com/topic-234873726_54762668
https://vk.com/topic-234873726_54762650
https://vk.com/topic-234873726_54762636
https://vk.com/topic-234873726_54762609
https://vk.com/topic-234873726_54762599
https://vk.com/topic-234873726_54762584
https://vk.com/topic-234873726_54762563
https://vk.com/topic-234873726_54762543
https://vk.com/topic-234873726_54762530
https://vk.com/topic-234873726_54762493
https://vk.com/topic-234873726_54762474
https://vk.com/topic-234873726_54762461
https://vk.com/topic-234873726_54762440
https://vk.com/topic-234873726_54762421
https://vk.com/topic-234873726_54762401
https://vk.com/topic-234873726_54762371
https://vk.com/topic-234873726_54762356
https://vk.com/topic-234873726_54762331
https://vk.com/topic-234873726_54762307
https://vk.com/topic-234873726_54762288
https://vk.com/topic-234873726_54762261
https://vk.com/topic-234873726_54762218
https://vk.com/topic-234873726_54762199
https://vk.com/topic-234873726_54762172
https://vk.com/topic-234873726_54762149
https://vk.com/topic-234873726_54762122
https://vk.com/topic-234873726_54762097
https://vk.com/topic-234873726_54762057
https://vk.com/topic-234873726_54762034
https://vk.com/topic-234873726_54762001
https://vk.com/topic-234873726_54761977
https://vk.com/topic-234873726_54761958
https://vk.com/topic-234873726_54761924
https://vk.com/topic-234873726_54761883
https://vk.com/topic-234873726_54761863
https://vk.com/topic-234873726_54761830
https://vk.com/topic-234873726_54761800
https://vk.com/topic-234873726_54761776
https://vk.com/topic-234873726_54761756
https://vk.com/topic-234873726_54761715
https://vk.com/topic-234873726_54761686
https://vk.com/topic-234873726_54761664
https://vk.com/topic-234873726_54761639
https://vk.com/topic-234873726_54761614
https://vk.com/topic-234873726_54761597
https://vk.com/topic-234873726_54761547
https://vk.com/topic-234873726_54761521
https://vk.com/topic-234873726_54761499
https://vk.com/topic-234873726_54761466
https://vk.com/topic-234873726_54761442
https://vk.com/topic-234873726_54760917
https://vk.com/topic-234873726_54760880
https://vk.com/topic-234873726_54760858
https://vk.com/topic-234873726_54760833
https://vk.com/topic-234873726_54760809
https://vk.com/topic-234873726_54760787
https://vk.com/topic-234873726_54760765
https://vk.com/topic-234873726_54760734
https://vk.com/topic-234873726_54760707
https://vk.com/topic-234873726_54760687
https://vk.com/topic-234873726_54760667
https://vk.com/topic-234873726_54760652
https://vk.com/topic-234873726_54760625
https://vk.com/topic-234873726_54760593
https://vk.com/topic-234873726_54760570
https://vk.com/topic-234873726_54760552
https://vk.com/topic-234873726_54760531
https://vk.com/topic-234873726_54760512
https://vk.com/topic-234873726_54760498
https://vk.com/topic-234873726_54760475
https://vk.com/topic-234873726_54760453
https://vk.com/topic-234873726_54760437
https://vk.com/topic-234873726_54760421
https://vk.com/topic-234873726_54760399
https://vk.com/topic-234873726_54760387
https://vk.com/topic-234873726_54760346
https://vk.com/topic-234873726_54760325
https://vk.com/topic-234873726_54760311
https://vk.com/topic-234873726_54760287
https://vk.com/topic-234873726_54760269
https://vk.com/topic-234873726_54760251
https://vk.com/topic-234873726_54760225
https://vk.com/topic-234873726_54760209
https://vk.com/topic-234873726_54760186
https://vk.com/topic-234873726_54760172
https://vk.com/topic-234873726_54760154
https://vk.com/topic-234873726_54760138
https://vk.com/topic-234873726_54760120
https://vk.com/topic-234873726_54760096
https://vk.com/topic-234873726_54760083
https://vk.com/topic-234873726_54760064
https://vk.com/topic-234873726_54760052
https://vk.com/topic-234873726_54760037
https://vk.com/topic-234873726_54760011
https://vk.com/topic-234873726_54759995
https://vk.com/topic-234873726_54759981
https://vk.com/topic-234873726_54759963
https://vk.com/topic-234873726_54759948
https://vk.com/topic-234873726_54759934
https://vk.com/topic-234873726_54759908
https://vk.com/topic-234873726_54759898
https://vk.com/topic-234873726_54759889
https://vk.com/topic-234873726_54759871
https://vk.com/topic-234873726_54759854
https://vk.com/topic-234873726_54759845
https://vk.com/topic-234873726_54759822
https://vk.com/topic-234873726_54759810
https://vk.com/topic-234873726_54759794
https://vk.com/topic-234873726_54759779
https://vk.com/topic-234873726_54759761
https://vk.com/topic-234873726_54759749
https://vk.com/topic-234873726_54759727
https://vk.com/topic-234873726_54759709
https://vk.com/topic-234873726_54759695
https://vk.com/topic-234873726_54759681
https://vk.com/topic-234873726_54759668
https://vk.com/topic-234873726_54759652
https://vk.com/topic-234873726_54759633
https://vk.com/topic-234873726_54759620
https://vk.com/topic-234873726_54759606
https://vk.com/topic-234873726_54759589
https://vk.com/topic-234873726_54759576
https://vk.com/topic-234873726_54759567
https://vk.com/topic-234873726_54759542
https://vk.com/topic-234873726_54759524
https://vk.com/topic-234873726_54759510
https://vk.com/topic-234873726_54759496
https://vk.com/topic-234873726_54759485
https://vk.com/topic-234873726_54759467
https://vk.com/topic-234873726_54759439
https://vk.com/topic-234873726_54759425
https://vk.com/topic-234873726_54759409
https://vk.com/topic-234873726_54759386
https://vk.com/topic-234873726_54759375
https://vk.com/topic-234873726_54759354
https://vk.com/topic-234873726_54759329
https://vk.com/topic-234873726_54759313
https://vk.com/topic-234873726_54759294
https://vk.com/topic-234873726_54759277
https://vk.com/topic-234873726_54759257
https://vk.com/topic-234873726_54759246
https://vk.com/topic-234873726_54759219
https://vk.com/topic-234873726_54759205
https://vk.com/topic-234873726_54759192
https://vk.com/topic-234873726_54759168
https://vk.com/topic-234873726_54759153
https://vk.com/topic-234873726_54759134
https://vk.com/topic-234873726_54759105
https://vk.com/topic-234873726_54759096
https://vk.com/topic-234873726_54759071
https://vk.com/topic-234873726_54759053
https://vk.com/topic-234873726_54759034
https://vk.com/topic-234873726_54759018
https://vk.com/topic-234873726_54758998
https://vk.com/topic-234873726_54758976
https://vk.com/topic-234873726_54758956
https://vk.com/topic-234873726_54758937
https://vk.com/topic-234873726_54758918
https://vk.com/topic-234873726_54758904
https://vk.com/topic-234873726_54758878
https://vk.com/topic-234873726_54758865
https://vk.com/topic-234873726_54758848
https://vk.com/topic-234873726_54758824
https://vk.com/topic-234873726_54758813
https://vk.com/topic-234873726_54758801
https://vk.com/topic-234873726_54758767
https://vk.com/topic-234873726_54758757
https://vk.com/topic-234873726_54758736
https://vk.com/topic-234873726_54758722
https://vk.com/topic-234873726_54758702
https://vk.com/topic-234873726_54758679
https://vk.com/topic-234873726_54758654
https://vk.com/topic-234873726_54758638
https://vk.com/topic-234873726_54758624
https://vk.com/topic-234873726_54758608
https://vk.com/topic-234873726_54758580
https://vk.com/topic-234873726_54758564
https://vk.com/topic-234873726_54758540
https://vk.com/topic-234873726_54758515
https://vk.com/topic-234873726_54758500
https://vk.com/topic-234873726_54758485
https://vk.com/topic-234873726_54758466
https://vk.com/topic-234873726_54758450
https://vk.com/topic-234873726_54758419
https://vk.com/topic-234873726_54758400
https://vk.com/topic-234873726_54758384
https://vk.com/topic-234873726_54758368
https://vk.com/topic-234873726_54758354
https://vk.com/topic-234873726_54758335
https://vk.com/topic-234873726_54758306
https://vk.com/topic-234873726_54758287
https://vk.com/topic-234873726_54758273
https://vk.com/topic-234873726_54758258
https://vk.com/topic-234873726_54758239
https://vk.com/topic-234873726_54758231
https://vk.com/topic-234873726_54758194
https://vk.com/topic-234873726_54758181
https://vk.com/topic-234873726_54758163
https://vk.com/topic-234873726_54758148
https://vk.com/topic-234873726_54758137
https://vk.com/topic-234873726_54758119
https://vk.com/topic-234873726_54758099
https://vk.com/topic-234873726_54758081
<?xml version="1.0" encoding="UTF-8"?>
<saml2p:Response Destination="https://local.internal.company.de:443/saml/SSO" ID="_f4b74c8bd287c774ff132ad648b74c33"
                 InResponseTo="a15je30i854ji72e54egg30bd3jg622" IssueInstant="2020-08-10T08:54:48.272Z" Version="2.0"
                 xmlns:saml2p="urn:oasis:names:tc:SAML:2.0:protocol">
    <saml2:Issuer xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
        https://local.internal.company.de:4443/idp/shibboleth
    </saml2:Issuer>
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:SignedInfo>
            <ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
            <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
            <ds:Reference URI="#_f4b74c8bd287c774ff132ad648b74c33">
                <ds:Transforms>
                    <ds:Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
                    <ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
                </ds:Transforms>
                <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
                <ds:DigestValue>+0000000000000000000000000000000000000+0000=</ds:DigestValue>
            </ds:Reference>
        </ds:SignedInfo>
        <ds:SignatureValue>
            00000+00000000000000000000000000000000000000000000000000000000+000000000/000
            000000000000000000000000000000000000000000000/000000000000000000000000000000
            000000000000000000000000000000+0000000000/0000000000+00000000000000000000000
            000000000000000000000000000000000000/000000000000000000000000000000000+00000
            00000000000000000000000000000000000000==
        </ds:SignatureValue>
        <ds:KeyInfo>
            <ds:X509Data>
                <ds:X509Certificate>
                    000000000000000000000000000/000000+00000000000000000000000000000000000000000
                    0000000000000000000000000000000000000000000000000000000000000000000000000000
                    0000000000000000000000000000000000000000000000000000000000000000000000000000
                    00000000000000000000/00000000000000000000000000000000000000/0000000000000000
                    000/00000000000000000+000000000000000000000000/0000000000000/000000000000000
                    0000000000000000000000000000/000000000000000+00000+0000000000000000000000000
                    000000000000000000000000000000000000000000000000000000000000000000000000/000
                    0000000000/00000000000000000000000000000000000000000000000000000/000+0000000
                    0000000000000000000000000000000000000000000000000000000000000000000000000000
                    000000000000000000000000000000000000000000000000000000000000000/00000000000/
                    00000+0000000000000000000/000000000000000000000000000+00000000000000000+0000
                    0000/0000000/00000000000000000/0000000000000000000000000000000000000000/00+0
                    000000000/0/00000000000000000000000000000000+0000000000000000000000000000000
                    0000000000+000000000000000000000000000000000000000000000000000==
                </ds:X509Certificate>
            </ds:X509Data>
        </ds:KeyInfo>
    </ds:Signature>
    <saml2p:Status>
        <saml2p:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
    </saml2p:Status>
    <saml2:EncryptedAssertion xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
        <xenc:EncryptedData Id="_00000000000000000000000000000000" Type="http://www.w3.org/2001/04/xmlenc#Element"
                            xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
            <xenc:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#aes128-cbc"
                                   xmlns:xenc="http://www.w3.org/2001/04/xmlenc#"/>
            <ds:KeyInfo xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
                <xenc:EncryptedKey Id="_0000000000000000000000000000000" Recipient="de:company:platform"
                                   xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                    <xenc:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#rsa-oaep-mgf1p"
                                           xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                        <ds:DigestMethod Algorithm="http://www.w3.org/2000/09/xmldsig#sha1"
                                         xmlns:ds="http://www.w3.org/2000/09/xmldsig#"/>
                    </xenc:EncryptionMethod>
                    <ds:KeyInfo>
                        <ds:X509Data>
                            <ds:X509Certificate>
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                00000000000000000000000000000000000000000000000000000/0000000000000000000000
                                000000000000000000000000000000000/+00000000000000000000000000000000000000000
                                000000000000000000000000000000000000000000+00000000/000000/00000000000000000
                                000000000000000000000000000000000000/00000000000000000000/00000/000000000000
                                0000000000000000000000000000000000/00000000000000000000000000000000000000+00
                                00000000000000000000000000000/000000000000000000++00000000000000000000+00000
                                0000000000000000000000000000000000000000000000000000000000000000000000000000
                                000000+000000000000000000000000000000000000000000000000000000000000000000000
                                00000000000000000000000000000000000000000000000000/0+00000000000000000000000
                                000000000000000000000+000000000000000000000000000000000000000000000000000000
                                00000000000000000000000000000000000000000000000000000/00000000000/0000000000
                                00000000000000000000000000000000000000000000000+0000000+00000000000000000000
                                000000000000+0000000/0000+0000+000000000000000000000000000/00000000000000000
                                0000000000000000000000000000000000/0000000000000+000000000000000000000000000
                                000/00000000000000000+00000000+0000000000+0000000000000000000000000000000+00
                                0000000000000000000000000000000000000000000000000000000+00000000000000000000
                                0000000000000000000000000000000000/00000000000000000000000000000+00000000000
                                00000000000000000+000000000000000000000000000000000//00000000/00000000000000
                                0000/00/0000000/000000000000+00000000000000000000000000000000000000000000000
                                000+00000000000000000000000000000000000000000000
                            </ds:X509Certificate>
                        </ds:X509Data>
                    </ds:KeyInfo>
                    <xenc:CipherData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                        <xenc:CipherValue>00000000000000000000000000000000000000000000000/000+00/000000000000000000000
                            0000000000000000000000000000+00000000000000000000000000000000000000000000000
                            000000000000/000000000000000000000000000000000000000000000000000000000000000
                            0000000000000000000000000000000000000000000000000000000000000000000000000000
                            0000000000000000000000000000000000000000000000000000000000000000000000000000
                            0000000000000000000000000000000000000000000000+0000000000000000000000000000/
                            0000000000000000000000000000000000000000000000000000000000000000000000000000
                            0000000000000000000000000000000000000000000000000000000000000000000000000000
                            0000+000000000000000000+00000+000000000000000000000000000000000000000000000=
                        </xenc:CipherValue>
                    </xenc:CipherData>
                </xenc:EncryptedKey>
            </ds:KeyInfo>
            <xenc:CipherData xmlns:xenc="http://www.w3.org/2001/04/xmlenc#">
                <xenc:CipherValue>0000000000000000000000/00000000000000000000000000000000000000000000000000000
                    0000000000/000000000000000000000000000000+0000000000000000000000000000000000
                    0000000000000000000000000000000000/00000000000000000000000+00000000000000000
                    00000000000000/000000000000000000000000000/+00000000000000000000000000000000
                    00000000000000000000000000000000000000000000000000000000/0000000000000000000
                    0000000000000000000000000000000000000000000000000000000000000000000000000000
                    0000000/00000000000000000000000000000000000000000000000000000000000000000000
                    0000000000000000000000000000000000000000000000000+00000000000000000000000000
                    0000000000000000000000000000000000000000000000000000000000000000000000+00000
                    00000000000000000+000000000000000000000000/000000000000000000000000000000000
                    000000000000000000==
                </xenc:CipherValue>
            </xenc:CipherData>
        </xenc:EncryptedData>
    </saml2:EncryptedAssertion>
</saml2p:Response>
To achieve this we use Java's built-in XPath functionality:

private XPathExpression setupXPathExpression(String xPath) throws XPathExpressionException {
    XPath xPathTmp = XPathFactory.newInstance().newXPath();
    xPathTmp.setNamespaceContext(new NamespaceContext() {
        @Override
        public String getNamespaceURI(String prefix) {
            // as per https://coderanch.com/t/649195/java/XPath-escape
            if (prefix == null) {
                throw new NullPointerException("Null prefix");
            } else if ("saml2p".equals(prefix)) {
                return "urn:oasis:names:tc:SAML:2.0:protocol";
            } else if ("saml2".equals(prefix)) {
                return "urn:oasis:names:tc:SAML:2.0:assertion";
            } else if ("ds".equals(prefix)) {
                return "http://www.w3.org/2000/09/xmldsig#";
            } else if ("xenc".equals(prefix)) {
                return "http://www.w3.org/2001/04/xmlenc#";
            }

            return XMLConstants.NULL_NS_URI;
        }

        @Override
        public String getPrefix(String namespaceURI) {
            throw new UnsupportedOperationException();
        }

        @Override
        public Iterator<String> getPrefixes(String namespaceURI) {
            throw new UnsupportedOperationException();
        }
    });

    return xPathTmp.compile(xPath);
}

protected String extractResponseSignatureAlgorithm(String samlResponse) throws IOException, SAXException, XPathExpressionException, ParserConfigurationException {
//   String xPath= "//*";
    String xPath = "//ds:SignatureMethod";
    DocumentBuilder documentBuilder = DocumentBuilderFactory.newInstance().newDocumentBuilder();
    XPathExpression xPathExpression = setupXPathExpression(xPath);

    InputSource is = new InputSource();
    is.setCharacterStream(new StringReader(samlResponse));
    Document xmlDocument = documentBuilder.parse(is);
    NodeList matches = (NodeList) xPathExpression.evaluate(xmlDocument, XPathConstants.NODESET);

    // manually traverse example XML to verify via debugger that the content is actually there
    Node signatureMethodNode = xmlDocument.getFirstChild().getFirstChild().getNextSibling().getNextSibling().getNextSibling().getFirstChild().getNextSibling().getFirstChild().getNextSibling().getNextSibling().getNextSibling();
    // is in fact "http://www.w3.org/2001/04/xmldsig-more#rsa-sha256" when debugging unit test
    String algo = signatureMethodNode.getAttributes().getNamedItem("Algorithm").getNodeValue();

    // is 0 for xPath = "//ds:SignatureMethod";
    // is 32 for xPath= "//*";
    int len = matches.getLength();

    return matches.toString();
}
I developed and verified the simple XPath //ds:SignatureMethod using freeformatter.com. Unfortunately it doesn't match any results in Java. Some research on the web suggested to configure a custom namespace context which you can see in setupXPathExpression.

Here is my unit test to execute and debug my code:

@Test
public void testExtractResponseSignatureAlgorithm() throws IOException, SAXException, XPathExpressionException, ParserConfigurationException {
    String samlResponse = IOUtils.toString(this.getClass().getResourceAsStream("/saml/sha256-response.xml"));

    String actual = filter.extractResponseSignatureAlgorithm(samlResponse);
    String expected = "http://www.w3.org/2001/04/xmlenc#sha256";

    Assert.assertEquals(expected, actual);
}
I don't know how to further debug the matching process or why this simple XPath doesn't match the node that clearly exists in the XML data.

javaxmlxpathxml-namespaces
