# Google Map API

## Find the latitude and the longitude of destination

Request format:

```
https://maps.googleapis.com/maps/api/geocode/json?address=1600+Amphitheatre+Parkway,+Mountain+View,+CA&key=YOUR_API_KEY
```

Response:

```
{
   "results" : [
      {
         "address_components" : [
            {
               "long_name" : "100",
               "short_name" : "100",
               "types" : [ "street_number" ]
            },
            {
               "long_name" : "Institute Road",
               "short_name" : "Institute Rd",
               "types" : [ "route" ]
            },
            {
               "long_name" : "Worcester",
               "short_name" : "Worcester",
               "types" : [ "locality", "political" ]
            },
            {
               "long_name" : "Worcester County",
               "short_name" : "Worcester County",
               "types" : [ "administrative_area_level_2", "political" ]
            },
            {
               "long_name" : "Massachusetts",
               "short_name" : "MA",
               "types" : [ "administrative_area_level_1", "political" ]
            },
            {
               "long_name" : "United States",
               "short_name" : "US",
               "types" : [ "country", "political" ]
            },
            {
               "long_name" : "01609",
               "short_name" : "01609",
               "types" : [ "postal_code" ]
            },
            {
               "long_name" : "2280",
               "short_name" : "2280",
               "types" : [ "postal_code_suffix" ]
            }
         ],
         "formatted_address" : "100 Institute Rd, Worcester, MA 01609, USA",
         "geometry" : {
            "location" : {
               "lat" : 42.27463729999999,
               "lng" : -71.80633899999999
            },
            "location_type" : "ROOFTOP",
            "viewport" : {
               "northeast" : {
                  "lat" : 42.27598628029149,
                  "lng" : -71.8049900197085
               },
               "southwest" : {
                  "lat" : 42.27328831970849,
                  "lng" : -71.8076879802915
               }
            }
         },
         "place_id" : "ChIJdzY3EFkG5IkRrW3cc4Yhw8Y",
         "types" : [ "establishment", "point_of_interest", "university" ]
      }
   ],
   "status" : "OK"
}
```

## Calculates directions between locations

Request format:

```
https://maps.googleapis.com/maps/api/directions/json?origin=42.27463729999999,-71.80633899999999&destination=41.43206,-81.38992&
```

Response format:
```
{
   "geocoded_waypoints" : [
      {
         "geocoder_status" : "OK",
         "place_id" : "ChIJmXfQH1kG5IkRxCVPUL0LAJk",
         "types" : [ "street_address" ]
      },
      {
         "geocoder_status" : "OK",
         "place_id" : "Eig3NSBCZWxsIFN0LCBDaGFncmluIEZhbGxzLCBPSCA0NDAyMiwgVVNB",
         "types" : [ "street_address" ]
      }
   ],
   "routes" : [
      {
         "bounds" : {
            "northeast" : {
               "lat" : 43.1363759,
               "lng" : -71.79333940000001
            },
            "southwest" : {
               "lat" : 41.4318382,
               "lng" : -81.449427
            }
         },
         "copyrights" : "Map data ©2017 Google",
         "legs" : [
            {
               "distance" : {
                  "text" : "600 mi",
                  "value" : 965641
               },
               "duration" : {
                  "text" : "9 hours 3 mins",
                  "value" : 32608
               },
               "end_address" : "75 Bell St, Chagrin Falls, OH 44022, USA",
               "end_location" : {
                  "lat" : 41.4318382,
                  "lng" : -81.3897891
               },
               "start_address" : "100 Institute Rd, Worcester, MA 01609, USA",
               "start_location" : {
                  "lat" : 42.2747238,
                  "lng" : -71.8066379
               },
               "steps" : [
                  {
                     "distance" : {
                        "text" : "351 ft",
                        "value" : 107
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 23
                     },
                     "end_location" : {
                        "lat" : 42.2752525,
                        "lng" : -71.80762199999999
                     },
                     "html_instructions" : "Head \u003cb\u003enorth\u003c/b\u003e toward \u003cb\u003eWest St\u003c/b\u003e",
                     "polyline" : {
                        "points" : "_x_aGnvguLG?EBE@CBCBCFAF?BAFCTCRCJEN]bACDCDA@A?C@E?"
                     },
                     "start_location" : {
                        "lat" : 42.2747238,
                        "lng" : -71.8066379
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "285 ft",
                        "value" : 87
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 18
                     },
                     "end_location" : {
                        "lat" : 42.2760079,
                        "lng" : -71.8073916
                     },
                     "html_instructions" : "Continue onto \u003cb\u003eWest St\u003c/b\u003e",
                     "polyline" : {
                        "points" : "i{_aGr|guLMAIEECa@G_AKWM"
                     },
                     "start_location" : {
                        "lat" : 42.2752525,
                        "lng" : -71.80762199999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.5 mi",
                        "value" : 771
                     },
                     "duration" : {
                        "text" : "2 mins",
                        "value" : 125
                     },
                     "end_location" : {
                        "lat" : 42.2734331,
                        "lng" : -71.7989797
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eSalisbury St\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : {
                        "points" : "a``aGd{guL\\_A\\gAb@yAjAkEf@iBp@kCZkAVaANWPi@ZiALc@hAeEJ[J]DKDIHOHMDIBIBGBK@G@I?G?IAMAQKqBEy@C_@?[AM@M?K"
                     },
                     "start_location" : {
                        "lat" : 42.2760079,
                        "lng" : -71.8073916
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "43 ft",
                        "value" : 13
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 4
                     },
                     "end_location" : {
                        "lat" : 42.2734224,
                        "lng" : -71.79881809999999
                     },
                     "html_instructions" : "Continue straight to stay on \u003cb\u003eSalisbury St\u003c/b\u003e",
                     "maneuver" : "straight",
                     "polyline" : {
                        "points" : "}o_aGrffuL?I?O@E"
                     },
                     "start_location" : {
                        "lat" : 42.2734331,
                        "lng" : -71.7989797
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.1 mi",
                        "value" : 228
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 73
                     },
                     "end_location" : {
                        "lat" : 42.271401,
                        "lng" : -71.79881
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eLincoln St\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : {
                        "points" : "{o_aGrefuLJEBAFEFEHEFCNAT?XAzAN`@Bb@@n@@`ADL@"
                     },
                     "start_location" : {
                        "lat" : 42.2734224,
                        "lng" : -71.79881809999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.2 mi",
                        "value" : 299
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 62
                     },
                     "end_location" : {
                        "lat" : 42.2716843,
                        "lng" : -71.7954256
                     },
                     "html_instructions" : "Turn \u003cb\u003eleft\u003c/b\u003e onto \u003cb\u003eBelmont St\u003c/b\u003e",
                     "maneuver" : "turn-left",
                     "polyline" : {
                        "points" : "gc_aGpefuLZ@Cc@KmBMaBIu@ASCSIuAC]Cc@QwCAc@"
                     },
                     "start_location" : {
                        "lat" : 42.271401,
                        "lng" : -71.79881
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "6.7 mi",
                        "value" : 10752
                     },
                     "duration" : {
                        "text" : "7 mins",
                        "value" : 407
                     },
                     "end_location" : {
                        "lat" : 42.18931440000001,
                        "lng" : -71.8475337
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e to merge onto \u003cb\u003eI-290 W\u003c/b\u003e toward \u003cb\u003eAuburn\u003c/b\u003e",
                     "polyline" : {
                        "points" : "_e_aGlpeuLDMDIBGFKN?D?HABABAFCDCFEDEDENUNURWTWXU`@WRM^WXe@r@[t@Wj@Qd@Kh@K^In@If@GVAXA@?tAAJ?v@@z@D\\BrCLzAHh@B`CLnAFn@BhBD`@@^Ar@AZ?bCEtACbACx@Cv@CfBET?VApAE^?^?d@@N?n@FZB`@Fb@F^Fd@Jf@NPDLDt@ZdAf@t@b@v@j@v@n@b@`@PRZZXZjAnAjDvDlBrBz@x@b@`@dBrAfBlAf@XRLbB|@\\P\\P~@`@d@Rf@PXJ|@X|@Zj@RXHVHp@Vt@VdAb@bAd@`Af@t@ZbAb@f@XHDt@f@d@X^TZTl@b@^V\\T`@XFDXRVPB@`@Zb@Xd@Zb@ZPLr@l@PP@@FFJNBBBBBBX\\RVX`@JPNVRd@LXLZL^FRFTJ\\BRDPF\\F\\BXF`@B^BX@JBX?Z@Z@d@@rA?t@?f@?dA@|A@V@D@d@@N@LB\\Ff@Hn@Jr@Pt@DTHXL`@HRJZDJFLFLJRLVb@r@PVPVPRRX`@d@p@t@lAxATX@@FHJLp@x@zAfB^d@NRv@`AnAdBz@lA^j@^j@|@vAlA|BZj@Zj@r@pA`@z@d@|@v@xAZh@v@rAtApBjBfC`BpBv@bA|BxBNNl@j@n@h@|@t@@@vAfAlBpArAx@xAx@hAj@`Ab@FD|@^p@VvAd@dAZlAZ|A\\`BVlAPxC^lCZbD^v@JdD`@vARt@Ll@L|@VdCv@v@XpAh@z@`@bAf@dAl@lAv@tA~@r@h@p@n@|@v@VVnBlBl@l@hIhIhJfJz@z@bA`At@t@\\\\VVt@t@h@d@`@^r@l@jA|@NJJH|A`Ah@Zf@ZbBx@l@Vl@VTJ`@NtDnAjA`@vJdDt@V@?@?x@X|CdApExAxAj@l@TdAd@bAf@`Ah@d@ZlAv@fDzBbCdBfExCv@j@x@h@b@XRLHFd@Vz@d@hAh@|@^|@\\v@Vf@Pl@RlAXd@Ll@Lp@N`Ch@jAXd@Jh@JdB^z@PRDbEz@fBb@~Bd@|@PPDbAJ"
                     },
                     "start_location" : {
                        "lat" : 42.2716843,
                        "lng" : -71.7954256
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.8 mi",
                        "value" : 1338
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 83
                     },
                     "end_location" : {
                        "lat" : 42.1906627,
                        "lng" : -71.8537649
                     },
                     "html_instructions" : "Take exit \u003cb\u003e7\u003c/b\u003e for \u003cb\u003eI-90\u003c/b\u003e/\u003cb\u003eMass. Pike\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003ePartial toll road\u003c/div\u003e",
                     "maneuver" : "ramp-right",
                     "polyline" : {
                        "points" : "ebo`G`vouLRLHDNHt@Xf@Rb@RVN\\T^XNJb@^`@b@j@p@RTV`@^h@NZ|AjCh@fARj@Vr@\\dAZjAXrALf@Nx@BFBT@N@P@P?N?PANALCLCNCNELGLELGLKNILONGFGFKFMFOHMDYH]H}@Tq@Nk@JY@G?E?G?IAMAOEi@Qg@UwDgAcBc@o@Mc@G}Cg@"
                     },
                     "start_location" : {
                        "lat" : 42.18931440000001,
                        "lng" : -71.8475337
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "108 mi",
                        "value" : 173586
                     },
                     "duration" : {
                        "text" : "1 hour 36 mins",
                        "value" : 5755
                     },
                     "end_location" : {
                        "lat" : 42.4826675,
                        "lng" : -73.6652516
                     },
                     "html_instructions" : "Keep \u003cb\u003eleft\u003c/b\u003e at the fork, follow signs for \u003cb\u003eI-90 W\u003c/b\u003e/\u003cb\u003eSpringfield\u003c/b\u003e/\u003cb\u003eAlbany\u003c/b\u003e and merge onto \u003cb\u003eI-90 W\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eToll road\u003c/div\u003e\u003cdiv style=\"font-size:0.9em\"\u003eEntering New York\u003c/div\u003e",
                     "maneuver" : "fork-left",
                     "polyline" : {
                        "points" : "sjo`G~|puLkAYMCc@OkBk@k@Q{@Ww@UcA]g@Ms@S_@KUIYKe@YWQIKMOGMIOGUCMCSAM?K?G@K@I@OFUDGR]BCZSJCHA^?NBRHj@f@HLj@vAPj@H^Lb@J`@Jb@Jd@H\\JV^j@?p@L|@Jp@Jz@JbA\\nCTfCPbBLzAJ`BFtAFdB@~@BfAJpDF~BFbBNrFHpADv@JvAJzAFn@LrAJ|@TfBPtAVvARjANz@R`A\\zAH`@ZpA\\lAh@fBh@fBj@bBl@dBj@`B~@pC@Bt@dCp@pBj@dBRp@L^b@|Al@hCTdATnAjFdZhBbKz@zE`AlF|@bF\\rBLr@PtA\\tB`@dDf@hDnApJ|@tG~CnUBJ@LNjA`@`CN|@?Bp@~DFZ`AtElAtFrChKpHnW?@nAnETz@XdAb@lBZrAZnAH`@v@vDv@hE|@pF`@zCL|@PnAx@zGt@dGRbB^vCj@pENhATbB^`Cn@|Dp@pDf@dCRz@Pz@Rz@Pr@ZtA`AlDH^Vx@Tz@J\\V`A`@nAp@pBRp@`@dAHXXt@d@nAXv@Vl@f@nAd@hA~AvDn@zAf@hAjApCbB~D|BpF|@rBx@pBHPv@jBhBfEj@tAhAjCN^l@tAp@`Bp@|Ap@~Aj@tA`AdCp@hBl@dBv@|B\\fAhAtDhAzDjA`EdAlDV|@~ApFh@hBxA`FnEjO?@nAdEVv@Rp@Vt@~ApEh@vAp@`BjAxCpAxCx@dB`@|@nArC|ApDbAdCRj@b@jAd@vA\\dALb@b@vAj@vBNn@VlAb@lB^vBd@pC`@lCNhA\\zCJhAHz@JpARfDJ~BF`BXrPHxFPlLNjKL~FDnARfEBr@LfCLzBBPHhAHr@B\\^dELxATlBP`BTjB\\nC\\jCJz@PrAX`CPvA`@`D^bDDXb@jDL|@XfCZbCj@pENhAj@|Ed@tD\\lCl@|ExAxLz@zGVrBd@tDVhBh@hDLz@l@bDNx@n@dD^hBRx@t@|Cx@dDRr@Rp@r@hCj@hBx@fCtAzD\\|@vArDnB`FxDrJt@lBz@vBdAlCrBjFn@~AhAxCh@zAl@hBt@|Bh@dBTv@~A`GXjAr@vCt@jDLp@Nr@d@dCl@bDf@lCXtAZbBt@|Dl@xCx@jEj@fClCtLp@tCdDzN`GxWpAvFtAvGfAxE^lAdIf^HZFZFXFXH\\FZFXDZFXFZD\\FXDZDZD\\F\\BXDXD^DZBZDZB\\BXBZD^Bb@BXBZ@ZBZ@^BZ@Z@\\@Z@Z@\\@V@b@@Z?Z?Z?^@Z?Z?^?Z?^A\\?\\AZ?\\A\\AZ?\\AZA\\AZC`@AZA\\CZC\\AZCXC\\CZC\\C\\CXEZC\\E\\CZEXE\\E\\EZEZEXEZGZEZGXG\\EZGZGXGXGXGZIZGZIXGZIZIVIXIZIXIZIVKXIVIXIVIVKZKVKXyAbEkAdDsCbIo@hBqApDe@tAQh@}@xCk@zBA?]zAi@`C_@pBc@fCQdA?DIb@[jC]rC[tDQdCSpEEp@GvCAvAClA?vC@zBBnCFzBHpBJ|BTfDXzDbAxNf@vGBh@n@vIfAhOJvAB\\BZ@RD`@JtAPnCJzARnCVfDNrBVpDZjELnBDx@HvAB\\Dz@Bx@Dt@Bz@DtA@|@BtA@z@@vA?xA?tA?x@AxAAz@CxAAx@ErACx@A`@A^CZCr@A^CXE`AEr@Gx@KtAKvAMtAOzAGr@Kv@OtASxAEZE\\If@O`AMv@Mv@Ox@UnAOv@WpAQt@I\\WfAI^W`AMf@St@Qr@Ur@Sr@Uv@Sn@KZKXIVUn@a@jAWn@c@hAWp@c@fA[p@Yp@Yn@Yj@a@z@S^g@bA]l@MTi@`A[h@_@l@MTk@|@m@~@mAjBiAdB_BfCg@t@{@rA_@h@}@vAk@z@k@|@_@j@OTkAhBkAhBm@~@kAfBk@|@{GhKs@jAuDxFcA~ASZoAlB_BdCKNgCzDcDpFcApBaArBoAnCuBnFa@fAeBjF_@pAe@dBiAhEQr@e@hB]pA_@tA[hAIZ_@tAa@~ASv@Qp@Qr@Sv@cD~Le@jBSr@K`@EPK^Uz@w@vCgB|G_@pAg@bBUp@Up@ITWt@a@lAWn@KXWn@KXWn@Yn@Wl@MX[r@Wh@u@|A]r@Yh@m@dAk@bA[j@]h@{@tAkAbB_ArA_ApAoBnCcCbD[d@o@z@s@~@mDzEq@~@mBhCq@|@}@nAsAhB}AtBm@|@]d@s@dAi@z@QXi@x@]n@y@xAy@|Ai@fAg@bAe@dAe@dAe@fA[t@}BhF_AvB[n@kAnCoM~YgB~Du@bBMXQ`@i@nAi@jAwCzGmAlC_AvByAhDu@`Be@hAqBtEqClG{@lBuB|Eq@zAe@fAsBvEg@fA}@vBOZs@~AKXUj@MZUn@KZSn@Wr@Ut@IZo@|BIZIXOp@On@Op@Kh@WpA[nBUxAQrAOnAIx@SrBGx@Gx@IvAIvAG|ACt@A|@A^CpB?rB?z@@vABvA@j@JfCDrAd@bJp@nMHxAv@lOh@vJZlGFnARpDPnDJnBHtAPpDHvAHvAHtAFxAHxAJtBHvAPjDF`AVfF^bHTpDTlCNxAHt@TtBJx@NpAXtBTnAZpBn@bDp@dDt@|CdAxD^rA|@rChA`DfC`HhBbF~CtItAtDzDpKvCfIbDbJVp@?@Vn@Pf@nAjDXt@tEdMNb@BD`AlCVn@Xz@bEdLb@pAr@xBv@hCZbA`@zAf@lB\\lA\\xAPx@Rz@Pv@b@tBZbBh@rCb@dCXpBXfBVnBPtAZpCNrAJlARzBNfBNxBDp@JbBHdBFhB@z@BjA@bB?lBA\\CpCCvAE|@IxBMnBMhBYvCUrBQrA_@~BUrAYvA]bBc@fB]rAs@~BY~@g@vAYv@k@tAs@`BYl@cArBaB~CcCtE{BfEoAbCe@z@Sb@]l@Ub@gArB}BlE}BjEcBbDoF`KcB`DiAxBq@pA}@nBe@jA[r@e@rAw@jCi@vBWlAGXUrAYbBMbAMbAOpAKrAEx@K`BE|@CdAC`A?FAjA?lA@hA@b@@p@?`@HtBFdABb@B^HfAJnA\\rCTzA@DZ`BLl@XrALh@t@tCv@pCf@lBf@jBt@lCpA~Ej@tBnCfKpA|Ef@hBTz@n@bCbAtDJd@DP@@Nt@Pt@Nx@Nv@Lr@Nx@Jt@Lx@Jz@PpAHz@NxAJpAFz@HvAFtAFzAB|@Bx@DvADhADhBFjBF`CJnDFfBDdBDxAFvAFtALvBL`BDd@?BD`@XvCN`APbAVdBVzAN`ATfAf@tBj@lBPn@Tr@J\\\\hAd@nAf@tA~@vBf@hAf@dAh@bAd@z@\\l@z@tAlAhBjA`B~@rAhA`BzCjEjAfBjAbBj@z@p@`Aj@x@h@v@rAlBx@lA^h@d@p@l@|@bAvAn@~@d@p@dAzAzAxBbClDV^\\f@Zf@l@`AZh@Zf@j@`Av@vAR`@n@pAr@zAXj@p@`Bn@~Ax@xBl@bBr@xBRr@Rp@\\lAZlAb@hBZlAXrA\\jBVpALt@ZjB`@hCTjBJ|@NpALtAPnBJrAJvAHpADz@HvAHpBDpBDtBBrA?zA@nBAnCAz@CpBEtBGvAErAKtBMpBIrAGx@KrASrCSjCGv@QrBMrBQnBMpB]jE_@|EWjDWnDShCOnBGbAKlASlCSpCMrAKtAOrBSlC]`FkAnPYrDU|CMbBG|@E|@En@?BEl@yAvQI~@MtAK~@]jCO|@a@zBQz@Sx@WbAYdAa@pA]fAWv@e@tAgAbDwAfE{@hCq@pBo@lB{@fC[~@}@jCoHrTyBvGiHbTkAjDa@jAEJ[~@i@dBcAtCwBrGm@fBYx@gD~JCF_@lAIXSp@Sr@_@rA_@`BYjAQz@Or@Or@UpAUpAEZMx@SrAE\\QrAIt@OrAIz@Gt@OfBGfAIpAC^A\\IlBA^C`@?VAD?VCfAAp@At@?^AZ?x@?z@?hA?j@BtA@jA@h@Bt@Bx@B~@Dt@HrBTfE^~HNnCTdFNnCLpCHrANtCVtFLhCLjCLfCF~@?FHtA?@FrAb@tIHlBTlELnCDv@B^FrAHtAHrAJfBDt@JdBHvAJpBLrBDv@b@|HTzDPxCDz@L|BNdCNfCFxAHjAXdGXvFD`A@FDhAXxFh@tKDr@@JFlAJlBz@zQTrEt@`QTbF`@~IRtER`EJnBJpBRhEJrBHvANdDLvBJtBJzBLfCNlCPjDJtBNdDTfELdCDz@FjAz@~Pr@nNVlFLnC^dHLpCJtBH~AJhBJrBJzBJnBHfBDt@\\vG^tHLdCd@vJHpA@b@Dx@Dx@Dx@B`@Dt@D|@FtADv@Dx@Dx@Dx@Dz@NpCJvBBz@Dt@Bx@D|ABtA@v@@z@?@@rA@tB?`@?rAA`AAbBCfBCtACz@Ax@Ex@Cz@?JAPEv@Ez@GtAIvAIvAIrAK`BI~AEl@IxAGdACf@ItAATCXGvAIhAEz@CZCZA\\CZG~@Ev@Gv@AXE^Gz@Ix@MnAOxAEXQvAMv@SrAKt@WtAUnAYpAQx@YnASx@YfAW~@cAlDsAzEY~@Oj@W~@oAlEyAjF_@nAg@hBg@dB]lAUv@Qr@_@nAo@~B]nASn@g@pBQr@Mn@Sz@Mr@WnAMv@Ox@Mv@QnAMz@WnBIx@OrAMrAOrBGv@Ex@Gz@Cz@GnAGbBGbBEhAEpAGxAEtACx@Ex@C~@Cv@Cv@Ez@C|@A\\GzAEzACv@_@nKAx@APAh@?VCxAAx@ArB?rA?F@v@?x@D~B@jADxABx@Bl@DlA?@@NBd@JvBDp@JvALzABVDb@Fn@Hz@Jz@Hx@Jv@Ht@F\\RvAPlAFZZrBRpA@Jd@pCb@rC@HJn@ZzALp@Jf@VhANl@J^XhA`@xAZdAHX^jAJXJZTp@`@fAb@hAVp@Xn@Xn@d@dAZl@f@dAZj@P\\Vd@PX\\j@Xh@^j@jAfBNPzFhIlAbBp@~@fLdPb@l@Zf@r@dAZd@Zd@f@t@`AtAl@z@v@fATXb@v@JNXf@hAnBl@fAb@x@N^HLFPf@fAn@`BN^Tp@HRBFn@pBl@pB\\lAZpAXrAR~@d@`CN|@Hd@TtARbB@FRzAPdBL~A@NHdADh@Dh@FbA@l@B`@?D@\\Bj@BrB@VBtB?d@BfD@rBBlGBvJDvJ?r@HbG?`@?N@H?h@BfI@`B@|C@rE@f@BnC@vA@xADhCB`@?L?D@h@Bx@LfFVnKThJXrLBtAB|@DzABnA?^@b@Br@@rAAzAArAAnBCxBCpBAxAEtBAvAAvAAn@A`A?rB@tBDtBFvBJfCJ|AJtARxBLlA\\lCXnBN|@TnAVpAb@nBVfAPn@z@dDjArEXhA^vAd@jBr@lC^vAPt@\\pAd@fBd@hBb@hBJ\\Nj@Rn@J^HXFNh@`BNb@HVd@nAHPTl@LXN\\Rf@d@`Aj@jAdAtBFHj@jAtF~Kb@z@r@tAzAxCxAxCz@dBzAxClExIr@vAx@`Br@vAv@`BRb@\\t@Xp@Xp@Rj@Zz@\\bAPf@Lb@^jAb@bBXhA\\|AZzATjARlA^dCHh@VzBNxARdCNzBLrCBx@B|@BjB@bA?hA?dBAnAE~BOfGEnAOfGGbCAb@?@Af@YpLQfHQbHSbICx@Q~GCz@GxBErAEz@Ep@C`@Cb@Gp@KtAOxAOnAK|@QtA[jBsBrMqApImBxLyAjJm@dEQvAGf@UnBSdB}@rJSnBqB`T]pDYxCABcCnWCRGv@UxBMlACRUlBU`BYdB]nBWrA]zAOj@ABMh@c@~AW~@a@nA_@fAqAlDeBjE[x@[x@Wp@o@~Au@bBe@dAi@lA}Rdb@kAfC]x@c@bAg@rA[|@c@rA[fAWz@YhAQt@YjAQ~@SbAY|ASrAYnBOvAOtAEd@OfBKvAGvAIxBCv@s@|T]rKQvFi@rPIvC]rKQpGG`CCbAAbEBvCDrBBz@VjG^dJXtGJxBFpBFrB@f@@p@@r@?~@?tA?tAAr@CxAIlCOhDUjEe@~ISrDOxCo@fLWbFo@nLEdAEfACbACr@ApAAnAAvA?hA@fABrABrAD~@FhCBz@JjDBx@Bx@JhDDxAHdD@b@BpA@t@?xA?\\?x@AnBCtAIhCM`FA^AH?PCb@C`AC~@K`DAr@AHAl@C~@EvACx@Ex@Ev@Ev@Gr@CZOxAQhAKt@Mt@Mt@Or@Qv@Oj@a@~ASr@Ut@oEbOq@zBe@|A]jAo@xB{@bDy@zCo@~Be@hBk@bC[jAg@bCSjAUpAG^K~@S`BMxAQjCC`@Cl@E|@CrAC`B?p@?n@@dBDbBFfCF~BJfDDpADbBDbBFtCH`DBxA@hBAhBGpBGrAIjAI`AGt@Ir@YvBYzA[|A]vAYbASn@Qj@Wt@g@nA_@|@g@`Ai@`AYj@_IzMWb@q@nAe@~@Yn@c@`AWn@Wn@Up@Un@_@pAk@rBWjAK`@WpAEZYhBSrAIt@MlAI|@MjBC\\AZEz@IbBE`AGrAIrAGvAMlCQ|DKrB[|G[xGInBKpBMlBMhBGz@KvA]fDi@vFYtCIn@w@zHWbCyA|NYhC{@rIQfBEr@IbAIlACf@Cz@E~@A^A|@A|@?bA?x@?d@?b@@n@@p@@\\D`A@`@DnAHbBNhDTvFHpBLvCFlAFbBDzB@\\@rBArAAtAAv@Ct@A^GrAEx@QdCKzAg@|GOvBe@tHKvAKrAOnBIpAWnDSjCMdBGz@Gt@Gt@Et@IbAGv@Et@Gr@Iz@Gt@Ir@Iv@Kv@Kx@Kr@Mv@Kp@Qv@Kl@Mh@Kf@Sr@Qt@Ql@Ut@Sn@Ur@Qh@Wn@M\\Ul@Uf@Wl@Yn@Wj@Yl@OZWh@Wh@KROZ[j@[h@[l@Yf@g@z@QZg@v@}@tA]h@]d@_@d@_@d@a@d@_@`@o@p@c@b@]Za@^c@^u@l@u@l@e@`@u@l@iA|@eA|@aAv@e@^s@l@[V}@z@]\\a@`@a@b@c@d@_@b@UXk@p@[b@o@~@IJSVMRSZ_@j@k@~@]j@]l@y@tAu@lAgAlBwA`C_BnCg@x@k@`A]j@[d@]f@OR[d@]b@UV[`@SV]\\QR_@^a@^SR_@^g@`@]Va@ZC@c@Za@Z]Vi@^i@^gAv@yAdAy@j@e@\\q@f@i@^u@h@UN_@Xw@j@u@h@sA~@yCtBa@ZqBvAc@ZUNe@^s@j@_@Za@\\c@`@a@^c@b@a@^a@b@q@t@_AhASVq@z@gA|As@bAiAjB]l@a@p@U`@gAhBcAfB]l@w@rAy@rAw@pAw@pAm@|@m@|@w@jAc@l@{@hAo@x@o@x@a@b@kAxA_AhA_AjAoA|AoA|AoA|AqA~Ao@v@k@t@o@v@_@d@_@d@a@f@}@fAoA~A_AhA_@d@m@v@q@x@q@x@k@t@s@z@{@fAo@v@o@v@o@v@o@v@o@x@o@v@_AjAoA|A}AnB_@d@a@d@m@t@_@d@_@d@_@d@o@v@_BpBo@v@_@d@_AjAmAvAcAjAo@r@y@z@i@h@eAdAcA`AcA~@gAdAaA`AcAbAqAlAaA`A_CzBaA~@w@x@MLu@x@m@p@cApAs@~@]d@m@|@o@|@eA~AaB`C}BdD}@pAa@j@a@l@[b@w@jASXs@`Ak@v@]h@iA`B_@j@EDs@hAINYf@i@`AcAlB_ArBYp@Q^M\\Yv@o@dBQf@Ql@i@bB_A`DgApDsArEIZ_@pAiBdG_BpFm@pBi@jBs@~BIVq@~Bw@fCoAjEe@~Ag@`Be@vAKZ]`As@hBYr@Uf@k@lAEHa@x@e@`Ak@`AeAnBeAnBeB|CiBfDuAdCCH]n@eAtBWl@MXc@jAc@nAWv@c@zA[jA[pAWrAe@lCM~@CPUpBKhAC^CZEf@AXIzA?@GnACz@AdAAnA?tA@z@@v@?Z@`@Dx@@Z@X@V@ZF|@D`@Ft@Fx@Ht@Fl@LbAVhBF`@VnBX|Bt@zFl@rEBRRzAZhCLjAFz@JjADh@JzB@RBZ@\\Bv@Bf@@fABzA@v@@rA@`@?^@vCDzG@zABdC@dB@lB@|A?xA@xA@fBBxB@zB@jABfABpABbA@ZBr@Dz@F`AFx@Bb@JrALpALnANlAJdAHr@TpBXjCPzATnB^fDJx@TtBRnBJr@P~AXjChAfKp@tFb@`ERfBBX@JTjBPbBLhALtAH~@FnAF~@Bt@B`A@bA@dA?xA?\\?XA|@C|@EvAGpAGz@Gz@G|@Iv@In@Eb@E\\Mt@YnBOt@G^[rASz@Uz@Sr@M`@[bAYv@g@nAWn@Uf@OZe@dAc@`A[p@e@dAe@bAi@jAoAlCs@~As@zA_AvBUh@Uj@g@tAM^Yx@_@pAM`@Sv@Sx@Sz@Mh@]hBUzAEPe@bDM|@k@zD]~BG`@CRCH]fAETCNc@tCU|AId@WtAYpA]tAYdA]fAc@rAa@jAaApCw@xBe@rAk@~Ac@nAYv@i@~A_@hA_@fAe@`BW|@St@[nAe@lBg@`CMt@Ib@UpAQ`AQfAWrBQjAEd@Ir@G^I|@Gr@Iz@El@ADKxAEl@Ch@G|@Cl@Cn@Cp@E~@At@ChACr@ArBAvAApA?vC?rC?r@AxA?bCA|D?xDAnEAxKAlEAxA?Z?d@Ar@Ax@C~AGhCCz@IvBWvGIfBKtBYdFSrCE|@SjCOtBMtAKtAWnCARK`AI~@QfBQdBSbBWxB[lCUnBYtBKv@ETM~@QlAG^[lB]nBc@fCi@fCa@nBQr@i@dCSt@Qr@K^IZQp@Oj@Wx@KZUt@Sj@Yt@c@bAM\\KRYl@[l@[l@y@vA]j@_@h@OT]b@QT_@f@ONc@f@OPONu@t@w@r@gA~@u@l@kA`A{E|DiA~@SPa@\\SPQPc@`@_@`@u@z@_@d@q@z@q@z@o@x@SXk@r@uBlCm@v@o@z@OPa@f@a@d@u@v@_@^g@d@a@^QLUPa@ZUNOLWNa@Vi@\\QJg@Xe@XQJq@^i@ZgAl@}@h@}@f@cFvCyBpA_GhDwDfCqAv@{AbAy@h@w@l@y@j@w@l@}AjAiA~@y@n@kB~As@p@yAtAu@p@c@b@SRc@`@q@r@c@b@_@b@s@v@e@f@m@r@s@v@ORa@d@cBrBo@z@q@x@q@~@a@h@k@v@_@h@o@`Ak@z@QVgAhBk@~@k@|@{@xA[j@a@p@c@x@?@q@jAm@fAu@zAYj@_AjByBzEa@~@Qb@g@hAc@`Ag@hAqBvEq@~Ae@fAaAvBe@bA]r@u@tAk@~@]j@OTOTQV]f@]d@ORa@d@QTQR_@^a@b@c@d@a@\\mBfBcFpEoAfAkDzCaBzAmAjAUTQRg@l@QTQTc@l@OTQV_@j@ORQXGJMRMXMVOZKVOXO\\MVIRMXKTKVKVKVMVKVKVKTKVIVKVKXKZIXIXKXIXGTIXKZGXGXIXGZIZGZG\\GXGZGZGZG\\EZG\\EXE\\EZG\\CXEXCZE^EZC^oLzmAc@jEE\\CZEXE\\C^EXEZE\\EZEXEXG^GZGZGZGZGXGZIZGXIZIZIXIZIVIXIVIZKVIXMZITIXMXKXKVKVMVMXKTKTMVMTMVMTMVOVyGfMMVMTKRMTOVMVMTKTOVKTMXMTMXKTKVMVKXKVKXKVKXIVKXIXIXKXIXIXIZGXI\\IXGXI\\GXGXGZGZGZEZGZGZE^EZGZCZE\\E\\EZCXE^CZC\\CZC\\C^CZA^AZAXC\\A^A\\A\\AZAZA^A^C\\AXA\\KlEsAbe@Aj@Cl@y@xXA\\A\\?ZA\\A\\A^A^AZ?ZA^?\\AZ?\\?^?\\AZ?\\?^@X?^?\\?\\@Z?^@\\?\\@Z@\\@^@\\@\\@X@^@Z@\\BZ@\\B^@XB^B\\@ZB\\B\\BXD`@BVB`@BZD\\BXD\\BX~BvVB\\BZBZDZBZB^D\\B\\BZBZB\\BZB\\B\\B\\B\\BX@\\B\\B\\BZ@ZbCxc@d@dId@|I|@dPDl@Bl@ZtF\\dGr@~MDv@Dt@t@zM\\bGb@bIPnD^hGh@zJZbGF|@Dz@p@dMB^B\\@ZB\\B\\@\\B^@\\BZ@Z@Z@\\@\\@Z@^@\\@Z@^?Z@Z?\\@\\?Z@Z?T?L?V?Z?\\?^?X?\\?^AZ?Z?^AZA^?XAZA\\A`@A\\AZ?XC^A^A^CZAXA\\C\\CZAZCXA\\C^C\\C\\C^yBp[m@tIMzBCPC^CXA\\C\\CZA\\AZC\\A^CZAXA^C^AZA\\A^AXA^A\\A\\?ZA\\AX?ZA`@AZ?\\A^?Z?\\A\\?^?\\?^AX?`@BrQ?jC?xB?rA?b@?b@@pEHhlA?v@@x@?~A?`@?X?^?\\?ZAX?\\?\\?\\AZ?Z?^A\\?\\A^AZ?\\AZA\\A\\?^C^?VA^A^AZC\\AZA\\AZA`@CZAXA\\C\\A^C\\AXC\\AZC^CZA\\C\\C^C\\CXC\\C^CZC\\CZCZE\\C^CZE\\CZCXE^CXCZE^E^EZCZeI|s@E\\C\\EZEXE\\EZE\\EZE\\EZE\\EXEZG\\EZG\\EZGZEZGZEXGXGZEXG^I\\GZGZEXIZGZGXI\\GZGXIZGVGZIXIZGZIXGXmFbTIXGXIZIZIZIZGXIZIXGZIZGVIZIZGXIZGZGZIZGZGZGZGZGXG\\EVG\\GXG^EXE\\EXGZE\\EXE\\EZCZE^EZE\\CXEZC\\C\\EZC\\C\\CZCZC^CZC\\C^AZCZC\\C\\AZC\\C\\w@hOEf@Cf@s@jMMxBC^AZC\\CZA\\C\\CZAZC\\CXCZC\\C^A\\C\\}AdYCZA\\C`@A\\CZA\\A\\AXA\\A\\C`@QfGKjEMlEAXA^A\\C\\A\\A\\CZC\\CZC\\E\\CXE\\EZE^EXEZGZGZEZGXGXI\\G\\GRGZKZIXIXIVIXKXKVIXKVKXMXKTKVMTMXMTKTMVMROVOTOTMTMPQTMROPQROROPQTONQPSPONQNQPQNSNOLSLSNQLSLSLSLQHULUJQHSJSHUJUHSFSHSFWFMDQFUDSDWFUDSBSDUBUBSBU@UBWBU@SBU@k\\tBS@UBW@SBWBSDUBSBWDSDUDSDUFUDSFSDUHUFSHSFUJSHSHUJSJSHSJSJSLSLSJSNQLSLQLSNSNONQNSNQPQNQPQPSNONQNQPSPMJSRONQNQNONURkDlDcAfAoAtAaB|AcA|@URQLQLMJk@\\y@p@SNQPOLONONQNOLQPONQRQPQPQRQROPQROPORORORONQVMNOTORORMROROTOTOTMRORMTOTMROTMTOVMTKRMVOVMVMTMTMVMTKVMTKTMVMVMXKVKVMVKVKXMVKVKXKVITKXKXeSpi@_EpKITKVKZKVKXIVKXIVKXITKXIXKZKVIXIXKZ]hAKZIXIZKXIXGVK\\IVuCdKIXIXIXIVKZKZIVIXIXKVIZIVKVIXKXKZIVKXIVKVeHjSKZKXITKZIZKXIXIXIXIVIZI\\GTGXIZGZI\\EXGXGZGZG\\GZEVE\\G\\E\\EXEXCZG^CZEZC\\EZC\\YfDeChYKdAIdAW~CEZC\\CZCZEZEZCZEZE\\EZG\\EXEZGXG\\EZGZGZGXIXGZGXIXIZGXKZIXIXIXIXKVKZIVKVIVMXKVKXKTKVMVKVMTMVMVMXOTKRMRMTQVKROTOTMRORORMRQTOPOPOROPQRORoBbC_CvCuAdB_BvB{@fAg@n@i@v@SXq@`A]h@]h@eCjEkBjDkEvI}@pBa@x@]v@Wh@g@dAgA|BYn@Yl@Yl@Yl@Yl@[p@Yl@[l@i@dA]p@[l@[l@[j@[l@[j@[j@]j@[j@]l@]l@]j@[d@_@j@a@l@[f@_@f@a@d@_@f@a@d@a@b@A?a@`@e@b@c@`@c@`@c@^e@\\e@^e@\\mK~HQLQLQNSNQNUNQNQLSNQNQPQNQNQPSNOPSPOPQRONQRQRORORQRMROTORMRMTMTOTMTMTMVMVKTMXKTMXKVKXKVKZKVIXKXIXIXIXIXIZGZIXGZIZGXEXG\\G\\EVEZE\\G^CVEZE\\C^EXCZC^C\\AZCZAZC\\AZA\\A`@?ZA\\?^?Z?Z?`@?\\?X?^?\\@Z?Z@^@^@\\?ZB\\X|K@`@Bn@PlG@Z@\\@\\@^@Z?Z@^?Z@\\?\\@\\?\\?\\@Z?Z?`@?X?^AZ?\\A\\AZA\\A\\AZC^AXCZC\\C^CZC\\EXCXE\\EZAHCPG\\EVEZGZEXGXGZI\\GXIXGTIZGVIXKXIXKXIXKVKTITMXKVKTKVMVMTKTOXKRMTMROTMROTOTMROROPORQROPOPQPONQRQNQPQNQNOLQNSNQLSNOJSNQLQLSNQLSJQNSJQLQLSLSLSJSJSLOJULQHSLSJQHUJSJQJSHUHSJw[zNSHUJSJUJSHQHQHUJQJSHcBv@SJSHSJSJUJSJSJSJSLSHQJSJSJSJSJSJSLQJSJSJQLSJQLSJULSLSLSLSL[P_@TsBnASLQLSLQLSLQLSLSLQLSLQLSLSNQLSLQLSNSLQNSLQLQLSNSNyAjASPSNQNQNQNSPQNQNQNQNWVQNQPQNQPQPQPONQPQPOPQRQROPOPORORMTORORMTMTOTMTMVOVMTKTKTMVKVKVKVKVKXIXKXKXIVIZIVI\\IXGXIXGXGXI^EXGZEXG\\EXG^CVEZEZCZEZC\\C\\CZCZC`@AZAZA\\AZAZA\\A\\?\\?Z?\\?Z?\\?^@\\@Z?^@\\B\\@\\@^BZB\\BZBZB^D\\BXD^BXDZD\\DZF\\DZDZDXD\\FZDZzBxNn@dEF\\DZF\\DZDZDZD\\DZD\\DZBXBZD^D`@BVBZB^@TB^@\\@^@\\@X@\\?\\@\\?^?Z?\\?XA^?ZA\\A\\A^A\\CZAZC^CZC\\C\\CZCZE\\EZE\\EXE^EXGZGZEXI\\GZGZGXIXIZGVI\\IVKZIXIVKXKXKVKXKVKVMVKTOXKTMVMTMVMROVOTORMTORORORQROROPOPQROPQRQPOPQPQPOPQPcQxPQPQNOPOPQRQROPQPOPQRQRQPOPMRQROROROPOTQROTORORSVORU\\UZw@jAW\\]b@_@j@[b@W`@{AvBUXORMTOROTOTOTMTOTMTMVMTMTMVMVKVMVKVQb@KVMXIVMXITKZKVKXIVKZKVIXIVKXIXIXIZIVIXIZIXIXGXIZIXGXyTv~@eFbTkCfKq@dCIZIXIXIXIXITK\\IXIXIXIXIVIXIXKZIXKXIZIXKVIXIVIXKVIXIXKVK\\K\\ITIVKVIXIVKVKZKXKXIXKVKXQd@Ob@KXMXKXKTIVMZKTKVGNELIRKTKTMXKTKTMXKTKTMXMXIRMVMTMXKTKVMVKVMXMVMVKVMVKVMVMVMVMVu@|AMTMVKTMTOVKTMTOVKTOVMTMVMTMTMVMTOVMTMVOVMVOTMTMRMVQVw@tAOTMTOTOT]h@MTOTORMTOROTORMROTORQTORMRORQTORORORMPQROROPOPQRMPQPOPMRSROPORSRMNQPOPQPQRQRQPONQNQLONQPQNQNQPONQNyArA}AtAONSPYVYXUTSPQPQLSNSLQLQJOJULSJSJULSJSJSJSJSHUJSHSFSFSFUFQFUFYH[J[HYFWFSDSDUDUFUDm@LUDSD]F]FWFUD_@HaATaB`@SDoAVkBh@cA^QF_AZe@PcG|B_C|@}F|BqErA_ATYFODUDi@LUBUDUBUDwARcAJQBUBUBSBW@o@DuCNsDNsFXgBPm@HiBZi@L_AX}@\\]Nc@Pg@Vi@Vw@f@i@\\u@l@SPwApASRa@b@a@d@OROPQTMRQV[f@a@n@OXWd@_@r@q@|AWp@Sj@CHIRM\\Uv@Of@e@bBYlAWnAS`ASdAOx@uDlSm@dDS~@ABc@tBIX_@tAe@zAu@vBe@hA_AlBs@lAa@n@_@h@eBvBwA~AaEzD}DnDiFzEuBnBi@f@wAtAmAlAuBzBsAxAc@d@wA~AgArAy@`AoAbBaApAW^w@fAcA|AQXU\\{@rAGJGJYf@a@t@y@|Aa@r@[r@w@fBWl@}@~Ba@fAuArE[lA}@vD]fBc@~BM|@a@nCQ~AMrAKfAGj@GbAOtBIvBSlFOfESpFUhGQxEK~BGtAItAObCEr@QfBOnAOhAUpAOv@WlA]nAe@~AOb@Wp@e@lAk@jAELk@dAWb@]h@s@fAq@x@s@v@o@p@w@v@aAz@uB`BeAv@IFuCxBqInGy@j@iEfDaDnCqEfEm@l@sBxBwCdD]b@GFUXg@l@mA`Bi@p@{AtB_B~Ba@n@s@hAuA|B]n@sAhCg@hAq@xAg@nA_A~BkBrFsAfEm@lBUr@Wz@e@bBk@pBaApDeAnEWjA[zAe@bCg@rCMx@c@nCa@rCKt@OvAQtAU|BQ`BMxAGz@IhAWpDKxBKhBGhBExAIpCEtCCzDElEArBA~A?nCA`E@jGB~E?z@@TBpB@rA?n@FhDJjFLjGHnCLrDPlFNlDLpCJtBXpFX~EP~CRlELnCRpEX~J"
                     },
                     "start_location" : {
                        "lat" : 42.1906627,
                        "lng" : -71.8537649
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "6.7 mi",
                        "value" : 10723
                     },
                     "duration" : {
                        "text" : "6 mins",
                        "value" : 353
                     },
                     "end_location" : {
                        "lat" : 42.514233,
                        "lng" : -73.78710579999999
                     },
                     "html_instructions" : "Keep \u003cb\u003eleft\u003c/b\u003e to continue on \u003cb\u003eNY-912M W\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eToll road\u003c/div\u003e",
                     "maneuver" : "keep-left",
                     "polyline" : {
                        "points" : "ukhbGxvr`MHlDF|BBnBDdB@rAB`B@jBDhF@vC@rDC|GCvCCzCCxBErAEtBKrCKnCG|@KtB]fFQ~BUpCWpCYnCK~@Ir@Kz@YtB]jC]jC_@jCe@fDiArHa@jCcAtGu@lEw@lEkAtGUnAWpAq@`Dk@fC[nAQt@o@`Cq@bCg@bBk@hBkAnDcAtCgApCWp@}@tByAdD[p@iBvDmF`Le@bAYn@Yn@MXWl@Wj@KZc@fAc@hAm@dBUp@Ur@Yz@Oj@Sp@Sr@]lAQv@[nA]zA]~AWpAWpAKp@I^Kt@UtAKv@Kv@Kx@Kr@Kx@StBQnBgCj\\oBhWSdCQpBO~A_@`D[jCa@zCQhAU|AUrAY~Aa@~Bi@fC_BdIq@dDqBxJcBrIwAhHaBfIe@hCe@lCc@hC[nBSrASrA[nBSrA_@lC}AfK}BvOKv@Mv@SrAUxAu@fFc@rCQhAQjA[dB_@|B[bB]dB[bBe@|Bq@|Co@~CSdAQ|@Ox@Kf@Q`AMn@Ib@ABMn@Qx@Ot@Qv@YrAId@Kd@gBrIMj@kAxFa@jBOt@YrAm@xCo@`DoBnJIZqBtJwCpNaAzEmAdF_@`B[xAe@zBi@lCOp@UhAMl@IXWdAOn@k@nBSl@Qn@Sj@Ul@Sj@]~@Uj@c@fA_@|@IPe@fA"
                     },
                     "start_location" : {
                        "lat" : 42.4826675,
                        "lng" : -73.6652516
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "14.1 mi",
                        "value" : 22713
                     },
                     "duration" : {
                        "text" : "12 mins",
                        "value" : 732
                     },
                     "end_location" : {
                        "lat" : 42.6939537,
                        "lng" : -73.8438455
                     },
                     "html_instructions" : "Take exit \u003cb\u003e22-61\u003c/b\u003e to merge onto \u003cb\u003eI-87 N\u003c/b\u003e toward \u003cb\u003eI-90\u003c/b\u003e/\u003cb\u003eAlbany\u003c/b\u003e/\u003cb\u003eBuffalo\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eToll road\u003c/div\u003e",
                     "maneuver" : "ramp-right",
                     "polyline" : {
                        "points" : "}pnbGlpjaMIFABKPc@p@OTQTWXONQNSNKJSLQJ[NIDQFQFSHMBQDODOBMBI@KBI@K?M@M@K?O@s@?_A?}@?_C?mKBG?E@a@J_DAwA?kB?uACaAAaAGe@EC?k@Ec@Go@Ik@Ig@Im@Me@MWGi@OYIi@Oy@YQGOIm@Ug@Ug@WUKWOa@Sg@[m@_@s@c@uFuDcAo@s@a@KEs@]MGy@a@{@_@qAe@aA[{@U_AWSEsAWi@Kg@Go@I_AKUAUCUAUAOA[AM?EAC?OAUCUAUAk@Ek@Ck@C_AEaAGa@Cu@EuAKi@GkAMeAOgAOm@K_@GcAQc@Kq@Oc@I[IoA[aAUuCu@c@M}@U_AUcAY_ASsAY}@QcC]oAMqBOcAEgBEwA?{A?{@BwAFk@B_AH[By@H_AJk@Hi@Hk@Ji@Jk@Ji@Li@Ni@Li@LWHYJk@NeAXeAXiBb@WH]Ja@Li@P_@LYJ{@`@m@VSJg@V{@d@e@XaAn@qChBy@j@y@f@c@Vy@f@SLmAp@EBu@\\g@XYLWL]NMF[N{@\\QJa@Po@VqAf@i@PqAb@sA`@gD|@}Bl@sAZgD|@wA^{@TqAZk@Li@J_ANk@Jg@Hm@F_AJUBsALWBi@Bi@BU@W@i@BU@i@@W?g@@U?YAi@?aAAi@AQAWAU?UCUASAk@Ei@CUCi@EeCSi@EuAO}@IUCaEe@_AMk@G[Ec@GUE_AM_AOi@Ik@Ki@IuAUaAS}@O_AQk@K{@SWE[Gw@O}Bg@i@KuCm@aFcAeCg@sCk@sCg@i@IUEk@Ii@GUCuAQuAOeDYq@E_AG_AE_DK_@AaBCmBCc@?_C@mB?iE?cGE_HIsEMkGUuF[aAGcDSs@GSAUCmBQc@C[Ci@E_CUIAa@Ck@GwGm@uV{BsCWuCWaCSwAMyM{@oHe@kDUmF]kBOYCQAUESCk@GUE}@OUEWEi@Kg@MSEUG_AUSGi@Q}@YUIQGUISIu@[YKUKc@SWM{@c@a@Su@_@CAOIa@SMIUMSKSKy@_@YMy@[QGWIqAc@qA[WGg@Kk@Ki@Ik@ISCUCUCUCuAKIAM?IAI?SAuAAO?}@Ek@ESAMAMAA?{AUc@CaAEwAIi@CQ?Y?i@?i@@m@Bg@DUB}@HUDYDg@JI@_@Fi@Lk@P]LiAd@QFk@RQHOHQJOLWNWPQNSPSNUPURWTWRWVWVYXWXYXOPc@j@a@h@Yj@i@x@i@~@Yp@e@bAsArDi@vAkHfTY|@mAbDwBxFm@zAs@hBsAdDwBtFy@xB{@xBq@bBm@dBq@bBm@bBg@xAi@xAu@lBs@nBm@jBi@tAm@bBk@bBm@bBm@dBg@xAe@pAu@pBw@tBy@rBu@fB{@nBcA|BcAvBoAfCiAtBcAjBoAxB{AlC}ApCoAzBiAtBoA|BwAfCsA`CgAnBmAnBaA~A_AxA}BhDgCdDgAtAyAjBgArAgBvB}BrCcEbFsInK}BlCgB|BuDpEsA|A{@bAkC~Ca@h@q@v@q@z@_@d@]`@e@l@w@~@wBrC{DzEsHlJmAxA{BnC{BrC{AjB}AlB_LhNiUbY[^[^WX]^[Z]\\g@d@g@b@g@b@i@`@e@Zg@\\c@Xc@Vc@Ve@Tc@Tg@Vg@Ti@Tg@Pg@Pi@Pe@Lg@Li@Li@Jk@Jg@Hk@Fi@Fi@Fk@Di@Bk@Di@@i@@k@?k@Ai@Ak@Ck@Ck@Ei@Gi@Ii@Gk@Ki@ImL_BaOoB{B_@aC[gBSeD[U?SCWCUCk@Cm@Cm@Ci@Am@?o@?m@?g@@a@?_@@_@@c@Ba@DsAJ"
                     },
                     "start_location" : {
                        "lat" : 42.514233,
                        "lng" : -73.78710579999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "1.3 mi",
                        "value" : 2045
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 66
                     },
                     "end_location" : {
                        "lat" : 42.708393,
                        "lng" : -73.858379
                     },
                     "html_instructions" : "Continue onto \u003cb\u003eGovernor Thomas E. Dewey Thruway\u003c/b\u003e/\u003cb\u003eNew York State Thruway\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eToll road\u003c/div\u003e",
                     "polyline" : {
                        "points" : "etqcG`suaMkEr@UFWFa@Hi@Ni@Li@Pk@Pi@Pi@Pg@Ri@Rg@Ti@Vg@Te@Vi@Xe@Vi@Ze@Zg@Zc@Ze@^e@\\c@\\e@^c@`@c@`@a@`@c@b@a@b@c@d@_@d@a@f@a@h@c@f@]`@]d@]h@_@j@]l@]l@]j@Yn@a@z@]n@Yh@W`@U`@W`@U\\U\\QVOVUXUZUZQVQXQ\\Wb@c@p@e@n@e@r@a@f@]f@_@h@[d@a@h@_@h@_@f@_@d@_@h@]f@_@f@]h@]h@]j@[f@_@n@[l@[j@i@fAm@~@"
                     },
                     "start_location" : {
                        "lat" : 42.6939537,
                        "lng" : -73.8438455
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "35.2 mi",
                        "value" : 56609
                     },
                     "duration" : {
                        "text" : "30 mins",
                        "value" : 1820
                     },
                     "end_location" : {
                        "lat" : 42.9436608,
                        "lng" : -74.39547229999999
                     },
                     "html_instructions" : "Merge onto \u003cb\u003eI-90 W\u003c/b\u003e/\u003cb\u003eGovernor Thomas E. Dewey Thruway\u003c/b\u003e/\u003cb\u003eNew York State Thruway\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eToll road\u003c/div\u003e",
                     "maneuver" : "merge",
                     "polyline" : {
                        "points" : "mntcGzmxaMWh@Wj@Yp@Wl@Yp@Wp@Wr@eCrGm@xAe@fAs@|A{AbDu@zAcAnBy@zAw@vAw@xAy@zAeAlBsEnIsAfCcBxCi@bAoBpDsAdCy@xAeAnB[j@i@dAmAbCi@fAk@pAm@xAm@`Bm@`BUt@KZO`@Qn@Qj@Sr@IX]nASr@g@fBi@dBk@fB_@hAy@zBc@jAiApCo@~As@|Ag@dAyBlEcB|Cy@tA{@tAsD|FsBbDmCfE}@vAeBnCoApBuB`DmBtCkA~AwAlBgAxAaBvBoA`BmA~Ae@l@oAbB{AnBaBvBoAbBm@x@SZ]f@Y`@g@t@e@t@m@dAg@x@MVo@fAe@z@[n@Yh@e@`A]t@_@x@_@v@Yt@c@dAo@~Aq@bBcAhCiAtC}@|B_A|BiAjCy@fBiA|BcAnBaAdBmAvB_BfCeA`BoHzK}@rA_AvAkAhBqAlB{@lAoAlB_@j@y@lAiAfB]j@y@vAe@v@Q\\k@dAkAzB]p@aAnBuBrE{IdRiCtFeGrM{BxEo@vAa@`Aa@`AWn@uAhDsCjHeDpI}C|Hc@lAg@lAo@~Au@jBk@tAuBpFuBnF]x@{BbGq@`Bg@lAc@jAe@hAw@rB_A|B_B`Ew@pB_@`AeAlCkAtC}A~Du@lB}@zBSh@{@xB_A~By@tBaAdCe@jAiAtCaBtEu@zBmAtD[`Ao@rBa@tAUz@a@xAYfAW`A]pAc@hBe@nBQt@WjAI^UdAqHt\\yAvGS`Aq@xCkBjIo@xCc@lBg@~Bu@fDI\\_@bB[rAc@pBuAlGg@vBqBdJWhAYrA[vAUjAa@|BWtAo@~Di@zDWrBIt@g@fEMdAUlBQnB]|CwArNs@tGOrA[`CG`@If@YfBe@hCWnA_@fBSv@WfAs@fC]jAK^Sj@w@~Bo@`B{@~BWl@uAlDUn@y@rBs@lBi@pAyAvDsAjDmA~CUj@{@xBiAvCo@bByAvDYn@c@dAe@dAYh@q@xAk@bAMT]j@_A|Ag@t@q@`AwAhBk@r@Y\\YXo@r@e@d@g@d@_@^sAfAWRIFA@SNmA|@u@f@k@^]RmAp@aAf@q@Zy@^mAb@g@Ps@VmA\\YHOB_@JwAZm@J_ANq@JC?c@FE@y@H[@}@Hi@BcADs@D_CJoETK?c@ByAH[@iBJqAFuAHeBLs@DuCTkBPaAH{@HC@e@D[DoBRaBT]B}Gv@aCZgBTo@H{@JuBVKBkAN_@Du@Jw@Hk@H_AJUBi@Fi@Hk@HYBSBg@FaAJ{@Hq@Di@Dk@Bk@B_ADaABU?k@@k@?uA@aAAY?oACq@Ci@CwAIoBM_AKg@E_AMaAOq@Ic@I_AQk@Ko@MICeAWs@Ou@SuAa@gBk@qAe@i@SUIi@U{@]aBw@_Ac@WOc@Ss@a@e@Yq@]aAi@gAo@{@e@{@e@_B}@oC{AiAo@oFwCaB_AiDkBgAk@}@a@{@]mAc@WI]Mc@Og@MKCi@Oo@Oc@K]G_@IIAYG]G_@EsAQYCUCg@E}@Gm@EcACMA]?m@Ai@?i@?U@k@@i@@iADgBNi@DWBwAPg@H{AXg@Jw@RUFo@PKBSFu@Ts@V}@\\MDYLc@P]R_@P_@Pi@Xe@TUN{@f@c@VYRs@d@g@^WRu@n@QLq@l@w@t@OLGFi@h@SRST[\\u@|@c@h@_AnA_ArAQV_@d@c@p@qAhBoAhBoBpCsAjBgA~AsC~DyAvBw@hAiA~AyChE_CfDsDlFo@z@_B|BkA`BeA|A}@pA_ApAo@|@UZSV_AjAeAnA}@dASTKNWTKN[\\k@l@q@r@cAbA_@^i@f@s@p@u@n@eA|@}@r@eAz@sC|ByAjA}AnAeAz@UPu@n@SNw@n@{AjAgA~@{AjA}AnA{AnAgA~@{ApAs@n@iAdAuAtAgAdAu@v@a@`@gBhBMJ{@z@aAdAc@`@sGvGiBhByBzBgBfBOPONc@d@yAdBiAxAmBtCi@~@uAfC]p@g@dAUh@Sb@k@tAM\\k@|AWr@_@hAUv@IX]jAQt@e@hBiCpKwA|Fw@xC{@rDm@bCg@jBq@bC_@nAo@jBc@jAQb@Od@Sb@Wn@e@dAOZs@zAw@zAoBpDcB|CoF|JcExHeEzHk@dAiC~EsAdC_ChEsAfCeBbDiCzEaB|C}AtCgBdDiC|EcAjBAB{@zAg@bAo@hAc@x@Yj@_DzFkC`F{@~A?@}@`BiAvBs@xAk@jA[p@aBtDe@hAM\\EJ]|@i@xAeAxCs@vB_A|COl@W|@g@hB[bAk@pB{@zCCJc@zAOh@k@pBq@zBg@dBcE|NsAxEcBbGoBvHc@jB]|Ac@pBg@jCa@~BIb@g@pCOhAIj@s@xEWnBc@nDCZ{@jIUtBWjCYvCSpBe@fFg@hFq@|Ge@zEi@rFWfCe@fFq@`H]hDSrB[lCKx@EXg@hDUlAGZ_@lBk@fCe@hB]nAg@dBw@`Ci@|AyApDeB|DmAlCoAlCO\\{AdD_ArBoAlCuBtEcBbE{@zBy@`C_AvCs@bCq@dCi@xBCLk@dCg@bC_@tBaApFiA`HCHcBdKkAbHuAnIcA~F{A~IWzACN[hB}Gha@cCvN}CvQm@tDUzAg@|Di@~Dc@bDY`CU~Ai@fEmEz\\_ExZ{AdLgDhWgCdS]~BuAnK_CvQyEp^Eb@q@bFwA|KwFbc@q@fF}@|Gc@fDu@~Fe@lDc@hD_@nCKz@u@~FoArJaBdMoAtJs@jFsE|]Gb@_B`MOfAoBjOeAbIOvAEZQtAIv@Ix@CZE^EZUnCQrBKtAGz@StCOpCEz@Ex@Ex@GxAErAGxBEvAC~AEtACbBC|GArC@vB@nBDzD@z@DpBH`DHzDD`B@b@Bv@jDjvAH|DN|Fr@~YBpADjCFbCDzA`@vNVbKHrDFpCDzADrBHtCHnDF`C@r@Bf@Bv@HpCFlCNjGRhIPhHFrCNjFLpFPhHJhERhIFrB@z@Bz@@xA@x@?|@?v@Az@A|AAl@Cj@At@E|@C|@Ex@IvAGx@Gz@SrBQpBOrAM|@Kx@QvASpAMv@Md@WpAs@bEYlAi@hCYnAQv@i@bCiAzE_AdE_BpHo@pCQx@eBbImI|_@k@dCc@lBuApGiBhIsClMwAvGkHd\\}@dEGTWhAsAfG]|AKd@Mj@Qt@e@tBUhAYrA[rAG\\Ml@S~@UrAu@bEi@dDIb@y@zFKz@QnA]vCi@dFm@rF]|CaA~IEh@Gj@M~@MpAOtASrBIn@MdAOzAK|@Gh@Q~A_@pDsA|LQ`BIx@q@jFs@bFSjAQfAcCrMe@lCUpA?DKj@Gd@m@tE]tDIdAUhDEr@Cd@KpBG|AExAEtAExBAl@AfA?|@A`C?r@BpF@z@@X@v@@`@Bt@@^@^@ZBZ@`@B\\Dz@LxAB\\B^DZLtAJv@Jx@Jv@Lx@N|@Jn@VrAJd@VhAXlARv@FZH\\r@jCtBtHTz@HX\\fA^rApAbEdA|C`@nAzDdL"
                     },
                     "start_location" : {
                        "lat" : 42.708393,
                        "lng" : -73.858379
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "244 mi",
                        "value" : 392656
                     },
                     "duration" : {
                        "text" : "3 hours 32 mins",
                        "value" : 12710
                     },
                     "end_location" : {
                        "lat" : 42.8385408,
                        "lng" : -78.79304809999999
                     },
                     "html_instructions" : "Keep \u003cb\u003eleft\u003c/b\u003e to stay on \u003cb\u003eI-90 W\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003ePartial toll road\u003c/div\u003e",
                     "maneuver" : "keep-left",
                     "polyline" : {
                        "points" : "{lbeGtjaeM|AxEdBdF~@rCb@pATr@bApCRj@jA|CTl@DNt@hBzAdDx@fBJPRd@`@z@d@|@n@nAtD~GfAxBnAxBb@x@bB|CpBrDdB|CnC~E|CvFtAfCdAlBfAnBzBpDdAlB~ExIzGzLfEpHlFzJvBjEbAvBlCxFvD|HrTve@bDfHjC|FbE`JnBdEx@lBv@bBzCvG~AjDjB`EdAzB?@rAtCzAfDfEfJ|B~EnAnCbAzBrCbGdDfGvCzE~CxErAfB~@fAlAnApBpBp@l@zC~BfBlAjBbAlB|@dJdE\\LfCvAtAz@hBrA`CpBvAxA~@fA`BvBt@dAnArB`AdBn@nAj@nA`A`CdAtCd@vAl@vB`@~APr@`@nBd@pCXhBXvBPpBLtAL~ADhALtCHjC@tCApCC~BOvEStGKnDGfBAdACzACnAApA?|B?rAFlDDfBDhBJtBZdFZdFXpEZrEXtEV|DZzEvAdUn@rJ\\vGHhBHtBFxADvAHvBFpDDpD@xBBvBBtDLxNFhHNzOBtDBnABdDHdIN|OBtD@x@@vABvC@x@?vA?|AAbBAlAAvAExAGpBExAGvAIxAGxAKvAOtBMtASvBSpB[pCYrBUrA[pB]nB_@nBWnAc@lBi@bCi@nBi@jBg@fBwAnEiApD}AlEqAnDq@bBwAhD{AfDcAvBqAjCeApBuErIy@|A_B~CcAvB{AhDkArCiB`Fm@dBw@`CYbAY~@_A~C_AxDe@jBeA~Ec@tBe@`CUvAw@jFCRq@dFc@nDu@|FQxAOpAOjAOjAa@jDw@hGCR]pC]pCWpCMvAQ~CCb@?DAj@CZCv@C|B?\\?~@@vABpDFtABv@D`ATfDP~ATpBPjAPpAX|AlC~MTrATtAJt@Hz@Hv@NtBJpBD|A?xA?tACzACt@C|@GjAEh@M|AUlB[rBW|Aq@vCg@jBq@bCeAzDoApE}@~CoAtEqAvEuJn]kC|Im@jBu@zBaApCaBnEuAnDYn@i@lA{@lB{@dBOVqA|B}@zAmBpCkA|AyAdByB~BmBdBuC~BYTu@f@a@X_B`AcMpGwNhHcBz@qJvEuE~B}QdJoAl@qCvAmAl@mAl@mAl@q@\\yAt@uAt@o@^{@j@e@Ze@`@gA`Ac@^q@r@u@x@a@f@w@`AU^q@~@Y`@c@p@{@vA_@r@a@t@_ApB[n@c@~@Sd@k@jAc@v@]n@U^U`@Y`@_@d@Y^QRw@|@c@b@w@v@o@h@k@`@g@\\]RUNYNSJYN[NUJsAf@mRtGsFhBgExAsBp@s@V{C`A_Cr@{Cv@eDt@aDp@a@J_ATuAX}Bb@kB`@_AT}@VsAb@eBn@k@RoAj@eBz@iAl@cBbA{@j@w@l@iAz@u@j@w@r@sArAk@f@y@x@_@b@s@z@_CzCaEjFuD|E_BnBeB|Bw@~@iBnBeAdAgDtC]V_@\\s@f@m@b@o@d@}@n@oA|@aBlAwAbAwCtB}@n@cAv@gAx@oA`AsAfAaAx@mAbAsAjAw@p@e@`@u@r@y@t@y@v@cD~CiD`DoAlA{A|AkGxGkF~FsAbBaBrBsAbB_ApAcBxBm@|@m@x@_ApA}@rA_ArAyCvEyBhDwAbCo@`Aw@tA{@zA{AhCw@vAi@dAu@zAu@|As@`BO^Sf@q@bBm@dBk@`BSr@k@hB]pA[lAe@lBYnAYtAWpAWtAUrAO|@EVG\\EZE\\MnAKdACNMrAIz@OpBKtAMtBKzAEz@IvBCvACxAAz@CzA?vAAhA?P?v@?b@?x@?T@H?x@@|@BrBBxA?Z@~@@vA@z@BtA?z@@|@?z@@|@?R?jA@lABxBBdCBzDBzCHzK@~DDrBBrCDvHB|DDpBHvFB`B@p@HvCJhEJtDL~ET|HJlCLtCPjENpENrDLfDRrFPlFDz@B~@FlCHdEBjB?nAAZAd@Ap@?X?|@@fBAxBAvA?f@CrACx@CnBCz@IxBIpBOtCK|AIxAKtAKvACb@QjBYxCYlC]jCWnBOdA]|BO`ASbAMx@WzA[zAs@tDOl@On@GVc@nBcAhEs@fC_A~CkAtDeAxCeAvC{AlEk@bBm@dBeAzCw@zB{BpGmDbKg@zAQf@?@Un@uA|Do@lBi@dBc@tAqAhEa@xAQr@q@hCw@~Cg@~BYjAe@~B_@lBm@fDUpA]nBqAxHm@hDoBfL{@dFUpAk@dDo@zDW|AgBhKcA~F]xBu@xEo@bEqAtIg@lDe@hDQrAiA`Ie@hD_@nC[rBI^Ir@?@A@E`@Mz@?B?@Id@k@lEYtB_@lC]dCa@jC]tBc@zB{@dESz@{@pD{@zCyAzE{ApEyBlFcCrFqAvCcBtDaBtDcGfNuBzEuBvEO^y@nBWr@Wr@i@|AaAfDi@vBMl@U`AKj@UlA[fBOhAQpAMhAMdAC`@Ix@KnAGdAGnAIlAEtBC|@Ar@AxB?hB@dBBhAFtBFxCFxCF`DDlBFlBJ`EZzNDbCBl@D|A@l@F|AD~@T|DJxARtBHn@\\zC`@pCb@lCf@jC\\~Av@fDZfAHZ`@pAnAvDfAxCzBhGVt@b@jAXr@`@fAXr@Tl@Vn@\\z@Pb@JVL\\Vl@Tn@JVH\\`@pARx@ZnAJ\\H^Pt@Pt@Nt@Lx@Lt@F\\DZJv@Jv@Hp@DZHv@B\\Fx@J~ABl@Bj@Bv@@x@B~@@fA?z@?zACpACvAGtAEt@Iv@Gd@Gp@Cr@Ed@G~@G|@MzASzBSvBWtCSvBYtC[jDS~BKbAMhBItAC`@Cr@Ev@Ct@A^E|AAfAAt@CbA?zA?`A?x@@vBDhC@n@FjBFnAH~AN`CV|CZtCJt@Jx@Jl@T|ANz@h@vCVlAl@zC^pBNv@r@lDnF`YnGd\\z@rEnB`Kn@fDn@dD^pB^fBZzABNR`AHb@Lt@Nv@TrAD\\\\tCJdAL|AHjBFvB@`C?l@AZA\\GrBGzAGz@QtBWnCWnC]lDSrBWpCQpBSrBWtCS|Be@`FKbAGv@e@bFg@|F]~DOpAOjB_@zDMtAIbAQjBSvBSrB[nCYpBWhBO`Ak@`Dg@lCiAxF_@jBYtAo@`Da@tBCRu@tDw@zDy@dEqB`KKh@ERo@jDq@~CQv@o@fD_@jByArHy@dEOv@WtAMt@Mv@SvAQtAKx@OjAGf@UpBEn@A@Ej@UnCGdAInAGxAIvBAl@ChACx@UxPGpEg@x_@ErEMbJU|OUdRAj@EvBCxBAxACxBAbBAnAAtCAtBAvCAx@?vCAzD?nC@vE?lCBnGBtB@xBBrDB`B@nBFpGHpDBtBHrCFvBJvCVjGDx@HzADz@HtAFvAF|@JvBLjCB|@@vA?|@?z@Ax@EzAKrBKvAOtAOtAMr@W|AWnASx@[nAc@vAs@pBs@dB_AtBi@hAoAlCQ`@Uf@Uf@a@nA[bAe@~AYlAOv@Ot@c@nCS~AMtAI|@Gz@Ev@Ab@Ev@A~@Cj@?j@?xA@zA@xABzABvABjB@bA@X?P@F@t@BrCBrCJjGJjG@z@JdHFjDXzSJ|GBbADlDFxFAtCCtBGvCSpFQnCOlBUtCg@tDIf@i@dDMn@UvA[vA}@zDq@`CW~@e@xAa@jAa@jAa@dAuFpNkC|GqBhFKXcAlCq@fBoArDw@|B_A|C}@xCuBtHmAxEeAtE{@~DoAjGaCvL}A`Ic@lBc@jBQp@{@bDi@fB_@jAg@|AOd@q@hBk@zAYp@m@|A[p@cAxBg@fAWd@OZi@`Aw@vAuBpDiA`Ba@j@}AtBu@bAi@n@s@x@w@z@m@p@kAjA[\\oAjAw@p@c@`@{AnA{ApAc@^e@^QNc@^c@^UPEB}GzFmB~AyD`D}E`EiA~@c@^c@^QNSNc@^SPc@\\QPQNe@^c@^SPQLQNSPOLSPQLQPSNu@n@SNQNQPc@\\e@`@e@^c@^c@^e@`@c@\\e@`@e@^c@^e@`@c@^e@^c@^c@^e@^QNc@^e@`@c@^SPQPc@^c@`@c@`@c@`@c@`@e@b@a@`@c@`@s@r@c@b@gAfAgBjBu@z@_@`@gAlA]`@c@d@c@h@qB`CQV_AjAsAbBa@j@a@j@m@v@]f@q@~@_ArA_ArAWb@q@bAk@z@a@p@OT]h@i@z@]j@]j@o@dAg@|@a@p@g@~@]n@MTMTi@bAk@dA[l@[l@[n@i@fA[n@[p@Yl@[n@Wj@{AfDcGzMYn@uBvEYp@k@jAo@xAg@fAKVoAnCeBzDaAxBqArCy@jBaBpDe@jA]x@MX}@hBgDtHmApCe@bA_@r@Wn@q@~A{ErKgKnUwBxEe@hAWf@mBjEkAhC[r@INg@hAg@hAYn@Yp@[p@Wl@Yn@}@lBaA|BgElJeDrHYl@Q^Yn@e@`AcAzB]x@g@hAYp@c@~@c@`AEJwB|Eu@dBc@~@EJUf@oApC}@rBOZKTyAdDi@nAk@tAaAfCM^oAhD_AtCIVKZUt@IZWx@Sn@[hAQn@Kb@Sv@WbAUz@g@vB_@dBYpAc@jBYrAa@hBSz@a@jBQv@Qt@K`@ENQv@]nAGRAHSr@IXSp@Qh@M`@M^u@~BUl@yAnE}@nCgBnFc@lAw@bCUn@w@~BWr@_@jAk@dBKXUt@iEfMeBjFi@~AUt@Yx@_@fA{BzGYz@Qh@a@lA_@jAQf@GNOb@}HxUKZu@`Ca@jAs@~BaAzCoA~Do@rByFrQA@?@kB`Gi@zA[|@]~@Sj@O\\{DdKmOfa@{A|DwC|Hu@rBe@xAq@tBc@zAo@zBsDvNERMb@_ApDq@jCk@zBoDlNm@bCc@lB[pAa@lBg@`CShA_AhFe@tCo@pE]dCCNk@|Eu@xHc@tFWxDa@vHGfA_AdRKtBaAdRG`BSrDGrAYpFa@`IM~BEhAGdA?BMhBK|AMvAMrAK`AIt@QpASrAY`BCNEXUlAWlAOn@WfA_@vAA?Ux@[hAUt@q@pBu@zBqAtDQh@ELmApDg@vAy@hCwAfEkC|Hy@dCaAtC{@rCa@xAW|@aBbG_C|ImApEeBxGw@rCkApEgE~OyDpN?@WbACF?BaEjOQn@oAtEi@xB?@s@|Ck@tCe@nC_@pC]lCWnCYhDe@jGU`DQ~BAD?BE`@AVGr@MtAMxAUrB[pCQtAMx@Kv@UvAOx@]nBWvA_@jBc@lBc@lBo@bC_@rASt@_@pAc@nA_@jAa@jAWp@Yt@Wp@c@hAc@fAgG`Ou@fBkFlM_Oh^uD`J[v@c@dAc@nAaA`DSr@YlAQx@Ov@_@jBMr@Kv@Kz@Kv@Kz@I|@Gv@Gv@G`AGx@EtAC`@Cx@Az@CxA?tB?j@@p@?p@BdABx@B|@D|@Dz@Fx@JvAH|@NvAHv@RvA`@bCLr@FVF\\H\\Jh@r@~C^dB\\zAb@hB^`BHZfBzH^~An@fCn@lCrDtO|EzS|DpPpAxFtBbJzErSXlAdAtEn@dDb@nCPrAXtBXnCFv@PvBPnCLzBDjAHlCBxB@vC@fB@zS@xb@@tHB``A@bN?tS@tC?rE?n@?h@@pF?rE?rS@xB?rE@lG?nI?vE?nA@zA@nD@`@@x@BvA@|@Bx@Bz@@|@Bv@D|@Bx@HvBDz@Dx@Dx@D|@LrBHzAFx@PtBFv@Hz@JtALnAn@|Gx@lIRtBLtATtBFx@NvAHx@RrBD\\d@hFNtAt@~H\\nDj@dGNvALvANvAPrBNvAVpCHv@D\\Hx@Hv@LzAHx@Hx@Fz@Fv@Fz@Fx@Fx@Fz@HvAHtAFvAHvAB|@FxABz@Bx@Bx@Bz@Bz@@|@@\\@z@@z@@z@@z@@x@?h@@n@?z@?xB?dAE`FAx@?f@CnACxACz@?HCp@EtBIrBIxBIvASzDIlAMtBKvAKxAOpB[nESrCUfDCd@El@MdBOtBGz@KtASrCa@xFCj@WpDSpCWpDOvB}@rMKvASrC[lEGx@KxAKvAa@dG_@jFc@hGWpDOtBC`@OnBMvB_@hFSpCOtBGz@Ex@Gz@Gx@A\\E|@CZC\\A\\C\\ItBGxAGvBGtBCx@GxBEvACz@EzAMlEOnFK~CGfCGxBm@lTq@tUMfDU|DEx@WxDc@xF[nD_@lDa@hDkAfJm@`EeNfcAeIrl@{Ixo@[zCWxCUxCSxEMlEC~A?vA?lDBbDHxCJ`DRdDVvDTlDNxBTjD|AjVpCnb@@ZPzBRzCfBjX|Evt@RbD\\~E^zFh@~HrExr@b@nGdG`_AHfALnBNxBT`DNbCLpBRrCRtCPpCTnDRrCRrCLpBPpCRvCThDd@fH`@lGn@vJZnELtBd@bH`@jG\\fF`@hGh@fIh@bIfAjPz@vMnAtR\\|EHjANhCfAhP@NJvAHtAJxAVzDPxCLvBDt@Bp@FlADfBBrA@`@@x@@jA@bA?z@?t@AtBGrCGfCKbCEl@ItAIvAIvAShDMtB[dFOdCw@hMY|Em@zJGjAG~@Gz@InAe@|Hc@zGOlCObC[fGKzDApBAvA?|A@lC@tADrBBd@JlCLnCNrBTlCVhCZlCbArGf@hCdAtFtBtK~BrLt@~DtAfHl@`Dj@vCnApGxAzHdChM~@`Fj@rC`@pBTnANr@n@dDLp@jDpQbAhFp@fDLp@Nv@fBhJv@`EVrAt@xD\\fBd@dC`@zBh@nChAfGn@~CTpAlBxJb@tBj@pCLp@h@fCH`@l@|CLv@P~@`@tBZ~APbAvBzKNr@\\hBTpAj@pC`C|L~AnIz@lETfA`@vB^lB`A~EbAjFt@|D~@zEThAXxATlANv@DZFZDXNz@DXDXDXBXD\\DZNpAF`@BZBVLtALvADr@Db@HtAFv@\\bFRbDNxBNrBBf@Fj@RfDJ~ANnBLlBJzAJtALrBDp@NrBF~@TlDLlBF|@Fr@BZDx@NpBPnC\\dFTjDp@dK@LRpCJ`BDv@Fn@@TDr@Bb@b@~HRlDPbDNrC^bHn@tLTbEd@zIPvCP`DTlETdEVpENnCRhDFtAP`DZtF^~Gb@vHTlEZzFZhGZ`GNjCTxDPhCPrBRpBD\\TnBL~@ZjBZpBRbA^lBb@jBl@dCf@hBl@nBPj@f@vAnAlDdB|E~BtGnBrFbAnCv@xBjGbQtErMhClHnCtHn@nBh@fB`@|ATx@l@lCBJd@`C`@dCH\\\\|BVnBPzAXtC\\xDtAtOVnCXdDFv@Hx@JzAFz@HnAF~AD|@Bz@B|@BtABnC?z@?`AArBAbACbBCr@GpBIdBKtBKvBOfDQlDUpEQnDOpCMnCOtCE`A[rGQhDO~CAZS`EG`AGvAIdB_@tHQrD_@jHWdFS`EMlCW~EGxAM|BUtE_@zHYvFUlFUpEGdA_@xHYlFYlGMbC[tGUxE]fHGhBGjCE|B?jB?lC@lB?dB@hB?rA@tC?tD@rG@pD@hG@rE@vC?rD@vB@tG@lE?~B@fG@vB?|B@pD@vE@pD?rC@vB?jD@`D?vB?xAAxA?^CvAE~AEvAIvBMxBMtBKzAKxAKxAMrBIfAGbAGbAe@fHm@vJQ~Bi@dIa@jG]nFKxBItAC|@C|@?BEvAChBAdBA~A@pD?^FtI@hB?xBDhIBtFFlN@t@?ZDjHDbKF~MH|PBnGBrE@zC@pCBpEBpE?pB@dB@x@@rA@tD@fBB`C@jB?n@BbABlABhABj@FzALtBDx@XnDb@`GRtCNxBTlCb@zFX|DJ~ADl@Dd@BXPzBZhERvCPvBNlBNvBJvAFx@LzARfCX|Dt@~JZdEb@fGTrCNrBVdDHhAFt@X|DJrAFv@RlCHzADl@B`@B`@Dx@BbAFnBBzABv@?b@@p@@rD@pD@xEBvMB`LB`M@|DBzH@vC@fG@pE?|B@pCArDGjHEjECxBCbDCzDIzHGjHG|H_@xa@IbJGlGIhJUhWMhNIhIO|PKrNKpJElDA~@A|@CvAGvBKjD_@fMUfIs@vUMpDIpCE`BI~BA\\GlCErBGrCEzBGfCQrJ_@pRW`N_@xQAz@Cx@Ax@ChACjAAz@?j@Al@A`A?vAAxAA|@?xAAzACtDAhDGpNAnCQx`@Uzg@AhDGlIeApr@[~SKdGQ|LG|DCnACvBAr@CdAArA?d@A^?\\?z@@tA?b@LfKVnSB|BR~OBbCF~D@hB@fA@j@@v@?p@@z@?r@?X@d@@`A?^?L@dA@~A@xBB|D@t@@dB?hA@z@@vA@rC@fA@~A@zB@fB@r@@`AD|I@hB@z@BpE@z@@tC@|@@vB@xABtC@vA@vB?`@@x@?xABxBN~W@`CFpH@lBBtABdB@t@@~@@|@BvABz@@r@@dA@z@@^@XB~A@t@@~@@h@BbA@n@BtA@b@@pA@b@@x@Br@@z@@^?n@Bz@BjABtB@t@B~ABxA@l@Bv@@|@@fAB|@@t@@`AD|A@v@@~@@r@DtB@z@B|@FlBH|Ab@nH?FJhBpAtTNjCDl@@LXfFTvDP`DPlC?BVnETpDLvBTtERfEFrCDtCBrC@x@ApD?z@GhEGfCAr@KlDMpDG`CGbBG`CEjAK~COjFQlFOfFUlHQbGIjCM`EKjDSnG_@lMMvDKpDE`AMjEEpBAz@CxAAfB@`D@`ABpB\\rS@v@BvABhBDnCHlDHxCFrBP~E\\dKVxH`AjYFlCDnBFbEHrDB|A@n@@p@B~At@pd@?rA?bDAn@CnBC~ACt@Cx@Cb@G~AMvB_@xE?DI|@e@|Da@xCAFO|@[bB_@lBk@fCOl@g@rBiAzDk@pBQn@s@`C}@|C{AlFIXIX_AvCgA~Ca@bAm@xAy@jBy@bBCBoA`Cg@x@qBfDiApBkBxCmCtEcCvEiAzBu@`Be@dAu@`Be@jAs@bBsAjDm@bBe@nA_ExLc@pAQh@_AvCkLt]iBrFmDpKeCtHqAzD{@dCIXa@lAc@tAmGlReD|JoBbGs@vB{ApEaFhOg@xAk@fBc@tA_@nAOf@WbAs@vCg@bCQ|@Ml@sDbTq@vDWxAa@pCUjBMfAc@pEMzAE~@MlBCj@Ez@EbBEzACfACtBA~ACbEEzKOjXAdB?tA?`@@pA@^@~@B`BBdABp@DdADfADh@HvABb@HfADd@Fn@Fr@Hp@LjAVrBZxBL|@^tB\\dBRjA`AlFJh@@BHb@Nv@^vBHd@@BH`@DTJl@rArH~@bFNx@`CzMP|@`@lC\\`Cz@rG~DjZNdAb@|D\\hDXpCpCbYD^TrBrAdNtCpY`@fE`@xDv@pHxDt^pA~Lp@|GPpAL`ARhAT`Bl@pDJf@BRJh@pA|GBXvC`PfChLpAtF?@f@rBl@~B`BjFx@bC`@`ApA|CvAvC|M~Vj@dAhb@vw@hAvBf@~@fC~EvAvC`@bAZn@j@vAp@lBbA~C`@nAj@zBj@|Bl@nCh@|Cj@hDb@jDNpALtALxAHnAVxDlA~UDn@x@hP~@hQXpE`@fHDj@F`A|@lOFxAFpC@f@DrB@jC?p@A|BE|BKdEMbFSnHa@lOInCKnDMtEKzDIzDw@fZC~@QdGi@`Sa@fPK`EWhJEfBInCCfAAj@CtAAlDBnELdINxIFtDL|HLbFRrE|Al[n@xL\\hHr@tNd@pJVbHjCzn@hAvSXhFb@bI~AtZRpD~AzZb@`H|@lL|@dMxAjSnFzt@xCha@NfCThCx@pLTpC|A~Tn@zLjAfVh@tJ\\jExA`QpAjObGlq@j@~G`A|Lr@~IXjDFn@JxAHz@?@\\zDNlBFr@ZbEnAfQ~@hN`AvNh@rHb@`Hv@fLh@xH^pFZrEZ|E^fF^lFJ|APpCRrCVvDPbCPrBb@lEJ|@TtBLdAX`CNbAPlA^pCNz@RrA^xBTrAXxAj@tChAdGh@pCj@xCv@dEj@|C`@bCdDrShBbLn@vDdAvGh@fDlApHdA~Gx@tFZrCL|@XbCb@jERlB\\lD\\jDp@`Hn@~Gp@|Gz@zIn@xGzArMPjAvBpQdB|Nd@|DXbCj@xE\\vCZrC^dDPxAn@bFnAbKZfCRhB@F@FfAhJJ~@n@lFb@tDDVp@rFnA`KrAbLn@pFh@jEl@dFlAhKl@`FlA~JjApJXdC^|Cd@|Dz@dHzDb\\NtAVjCZbCx@~GXbCl@~Eh@lEp@|FXbCThBf@|Dh@pEV|BNjAVtBVpBHn@L~@\\rBp@bDXlAT|@d@hB^lAXz@\\bAb@fATn@f@fAZt@f@bAh@jAZn@|@dBt@~Ad@bAxA|CxDbIbAvBxBpE`ArBv@`BvBlEhCpF`CbFh@dAl@nAnB|Dv@bBnAjCpCxFb@z@x@lBnEhJlGtO@B~B~GtAdE~AxEtAbExAjEhG|Q|@jCv@`CtA`El@jB`@nAt@~Bz@|Ct@`DbAzEf@jCn@bDp@fD`@pBrA~GRbAVrAh@fCVrAf@fCXtAf@dCVtA^nB`@lBf@hCp@dD^nB^jBXtAVpA^lBXpAVtANt@VrAXrAVpAVrARt@VnARv@ZjA^pA\\jA^lAb@lAl@dBdAvC|AdE`CrGv@zBp@fBnAnDfAvCpAlDbAtCfAtCnAnDz@~Bx@zBl@dBn@dBb@jAf@hAp@`BbAvBrAlChHrMd@x@rCjFjHxMpBtDnC~ErErItDjH~MzWfAzBfAvBpBxDlAdCt@`Br@bBb@hAd@jAjAlDvArEtAhEvBxG`AxCvApEvAjE~AbF|@nC|@rC`CrH`ClHhArDj@lB^rAb@jB`@bB`@jBh@|Cr@rEdBnLh@pDV~Af@hDbA~GbA|GjAtHdAdHv@lFLx@`ArG|AjKn@jEdA`Gv@bEnBhJlBbJzIjb@~DlRf@`CbBbIxCpNrDfQvCnNxCrNpGpZhDbPRdA`@hB^hB`@jBXxA`@rBLj@b@nCZlB^lCXzB^fDRzBV`Db@nGbArO^rFXfE~@pNZlEXlEd@bHVrCRxBNpAHt@XxBXfB`@bCd@zB^dB\\vA^vAdAnDj@fBTp@r@hBn@~AjApCrBrEvA|Cz@lB|B`F|BbFlB~Dz@pBb@~@fB~DdAbChAxCHR`@lAr@tBl@xBh@rB^vA`@pBp@hDf@fDn@pEjCvRT~AZ~BjAtIlA`JHl@d@nDdCbTvAdMRdBV~BrFpf@XlCV|BJpALxALrBFdATzGD|BHrPHlG?^FtL@r@@jA@~F@pCB|BHtC@l@@l@H~AFbA@PDh@Dx@Hz@Ft@`AfKt@dHNrArBtSV~BLxALtALvAJrBHzAFdADlBFnB@f@LnHXjRTzMRbMDvBFvAF|ABz@NvBDv@LxAN~AFl@NrAjA|JzXt}BjC~STpBPrANxAP|APpBFt@JxAHtAD|@Dz@Bx@D|@BdA\\pTNtJHpGFvCDrCBhA?PDpCFrCB`CBlA@t@@xAFbDHtF@PFzD@lA@nA?fAAdAApA?VA`ACn@CfACv@G|AItAIdBQrCs@lLsArUKlBObCc@`HiArROnCCx@GhAEzAAn@Ah@Af@AfBAn@?h@?d@@`@@`B@v@?^@h@F`BDdADbADd@HlANjBNdBJ`APtAVpBRnAN~@Ll@VtARhAVjAfApF~@lE`A|Ex@vDb@zBtAvGd@zBXtATnAP~@PbAZfB\\bCXjBPrALfAVtBPlBH|@JhATvCJ`BFfAFbAFxAH`BFfBD`BBfBBlBBvC@`A?~@?t@ArAAfCAvC?|@?z@?lCFdG?lCAv@?x@?tG?|AAzBCxBAjBAv@Az@?~CAxA?nBA~AEbPArC?XAbF?xAE`LCtKAjGErN?dEAxDCpDAlDExOEbEGdEIxDCnBEdBAlAEtACbAAbAK`FGtGChA?VAn@WjLIbFsAtn@a@|Ha@jFi@dFSbBWdBYvBYhBw@dEYrAm@lC{@tDcAxDk@hBWx@[bAmArDqAzDeJnXeAzC}@jCQf@CH[~@qDxKeBdF}AnE{@jCqGrRo@tBm@rB[hAi@rBe@tB_@dBk@fCYvAa@zBw@rEUbBKl@?@Q~AyAbPc@~FMrCIrBC~@CrAExBGjFCtDO|LArBC~CEpBCpAE~@GxAKnBOrBQ|B{@zHQpAUtA}@~Ei@dC_@xAa@`B]nAg@hB[jAi@jBs@jC{@~Cm@`Cs@dDc@pBWpA]jBUxAShAU|ASxAQrASlBQzASrBSvBOpBMvBMrBKbBGlBKrCItCCjBC`BAvDApD?dB?jAAnB?~B?dBAhB?|AAtB?vB@|B@TAtB@pGBnFDnHH|GFfGNzMHfJJvHb@pb@RpSRrRDbDN|MF`G\\xZB`ABjGBpDBpD@tABvABdCBhD?lDBjH?xG@jC?nB?bC?nC?xBAvEAnDApDApCA|BChDCdDAjDEfDAnCAt@EpFGfFEvGE`GEfEGnGEnECpFInJKhKApBEdECvEGnEGbDC|@ChAIlCEz@KxBUbEG`AKzASvCSdCK~@u@zGOfBa@~D_@rDa@bDu@nFq@~Eq@`Fi@~DIx@MnAYfDSnCIhBKnCAb@Cr@CxACjAAtAAxAAxAA~AArAAnBA`ACzBClBEvDG`CGlBG~BInBKnCIxBMnCGxAIxBIrBOpDc@rMM|DGtBEdBCfAI`EIbEq@nd@MjJOdKIxECpBGhFSrLO~KCtAEvCC~BCpAUlNMnKEjCC`BCtBGvCEdDAbBAvBAtB?xA?z@AjHAdCC`F?jF?tD?vBArCAtCApD?rDCjG?zDAnECvCAtBArGAjCAvBAxAAxAAvAAt@A`AEvACzAEtBCtAEzAExAGxAG~AEpAMpCGvAGjAIhAEt@E|@Ep@IdAMrBKvAEh@KjAKvAIz@IhAGh@MvAWnCOvAMtAWrBc@tDY|BIv@}@jHw@~Gy@~Ge@hEs@bGg@hE_AzHwSrfB_DhX}G~k@yDx[mArKsBzPsBbQwFze@sCbVUvBg@dEWlCSvBI|@Ix@MvAOtBQtBSrCEn@OzBOzCG`AKhBMvCIrBGxAGvBIpCKtEKdFSbJQhJQ`IMrGMzFMtGGtBE|BClAS|JGpCWrMKfFCp@?NG~CEjCEnBMpGa@xRQrHW`MK~FK`GCn@Ap@CtAGdDQhIU|KMzFMtFMtGCnAMzFKjFEbCMtFGlCEjCMfGAj@A`@Af@Cf@UxKYpNKvEIxEInDEhBElBAx@EnAGrBCz@InCKbCWdGQbDUzDInAOpBUbDc@jFk@xFKfAKt@Gd@OtA?DUfBWvB[fC_@nCi@rD_@bCM~@GVE\\ENc@hCQz@IVOt@_@`B[lAm@xBs@~BUl@u@zBe@fAw@nBq@zA_B~CoC~EaChEoDnGqC|Ei@`AkBdD_@n@?@]j@kBlDoAhCoAlCs@`BGPyAnDo@dBs@pBm@jBY|@c@tAm@vBW`Aa@zAQv@c@fBe@xB[|Aq@hDUtAMr@[pB]`CUbB[nCK`AW`Cg@lFa@hEa@bEa@bEa@lE_@rDe@bFWfCQrBInAOfCIzAO~DGnBCvBAfAKdK?ZCbCSxVCpDEvGA`@?b@Az@EzCCjCC`BChAEfAKpCIzAIvAIrAAHMnBQtBYpCSlBMbA]jC[rB]rBUtAWpAi@hC[vA[lAYnAm@`CiAxDyBvGkAfDe@tAgGpQiEbMeCnHoC`IeC~G_A~BoBrEgCtFqCdGcAvBsCdGeCnFmC`G{BzEo@vAmAtCg@nAa@hAM\\IT[v@e@vAg@zA_@lA_@lAc@`Bi@pBSr@[pAMj@Sz@o@jCIZIXKd@Oj@_A|DeBhHuAtFo@hCYnAsAtFw@`Do@fCMh@U~@w@dDaA|De@lBe@lBYnA]rAe@lB[rAUx@a@dBcE|PiDlNoBfIyB`Jw@dDk@zBg@tBe@nBSv@Mf@ENGXMf@s@xCe@nBg@nBe@nB[rAe@nBg@nBe@lB[rAo@jCe@nBe@nBOl@U`Ac@nBYvASbA_@dBe@nCWtAKj@Il@c@lCo@nEUfBYbCUrBUxBE`@Iv@i@pGOvBM|Ay@~JQxBUxCMzAEl@WdDYpDUtCQxBQxBUrCWxCKvAYtDWxCQxBQxBKtAQzBMxAKzA[tDOpBUtCQrBM~AOzBG|@Ev@IzAGjAOhDMhDGzBErBCzAAZCpCEtE?~@?lBBvEFjGHpFHtFN|JNlLHhGB~AFjDNxK@d@HnFDrCJjHFpEFrEFpEDtBB|BDpCFnDFjFF~DDpEB`FAhCAnCA~AAz@CrAAz@CbACpAGhBGhBMdDGdAIbBUvDWlEUbDWjEKxAKbBE|@IhBKrBGzAC|@AZErAA`@GzBA\\Ax@Az@EpEAz@?tC?tA?`@?z@@rBBzB@tA@hABpA@|ABrCBxB?fA@JHrJXfZBjEHpLJnK?l@@d@@h@HrGFrG@h@@dBHzIDdG?b@NlLDxEBxC@tABxA@vBBtBBvB@vB@zA@xA@x@B|@@l@DrABp@D~AHnBH`BBn@Fz@D|@Fz@Dv@Fz@H`AH|@Fp@HdALhAHv@LxAHt@~G~n@TvB^pDb@~DR~Ab@fENpATvB\\xCV`CZxCXlC`@pDTrBTpBVpCRrBTtCNjBJ|ATtDLrCLpCFtBF|AHfEBt@@fADvBN|JLpHPzJ@t@\\fTNdIBjAD`CHvFJjFD~D@dB@hC?V?`A?nBAxACxCIrGQvFOtEW|E]hFg@jG}AlRCZmAzMOnBQlBcArLUpCGp@O~AaDr_@]vEYpFUzEKjEGvHCnC@vB@vAFtF@fBBdBb@l`@FxEd@fb@jAzeAn@|j@DxEFjFBlABdBB~ADvADvABx@FvBLvCNlCHxAHvARtCPtBPpBFx@RtBNxATnBPtAVrBXrBXnB`@jCTtATrAVtANx@Nv@TnA`@nBXnAb@nBZpAXlA`A|DpAtFd@lBpArFbBdH`A~DvHx[XnAH\\HXPt@ZpAb@lBzAlGn@hC~@~Db@jBzAnG`CxJ~@|Dt@~Cv@bDj@dC\\rAt@`D`@hBXrA`@lB^jB^nB\\jBTrAZlBv@fF^hCRvAb@jDXnCNtA^jDTlC^rEJtANtBPnCNpCLtCJtBBv@JtCHzCHbDDvCB|CBxD@lCAtDAfHCbSAhLAnLChSClTChMAbLAhGAtD?pDAjFCrRClPAdNApAAzMCtPCrUCdTCjNAlQApHA|KC|KAxH?fIAdEA`GAfDCdLAbHA~G?nBAzC?jBA`C?jE?bC@nC@bC?N@jAB~BBtBHvDBrAJrDJtCDnAHzBRlETfFNxC^hH\\fHb@zINrC\\`HNpDLrDTdIDtBFtDDpD@X@tB@tD@jEAjFCxEGzHGbKi@vy@G|KKlOSpZK|PCnDAfAC~FItJCtH?LEzHGlH[hg@G~ICnFGhIMdUEpFIxIIvOCvECfFC~BAvCElFMlR?hBEjDG`Oi@dfAC`HCrCAtDKpSG~KCnDArB?~@?z@@nGBvBDpDHnEDtABxABr@F~ABz@NrDPnDPpCNbCN~BTpCZrDXrCLtA`@hDZnCVrBHn@`@nC^hCd@rCb@bC|@bFTlAnBrJlBpJhAvFF\\|FpYj@pC@JdIba@d@~BzP`{@rB|J~AdIb@xBb@rBb@zBNt@|BfLNv@VpArAvGbDfPhAxFjBjJj@pCVtAVlAP`AJf@P~@Lz@Lz@Lv@Hj@Hn@P~ATtBLfBH~@Dr@Dt@LxBBl@BfABr@BvA@d@@^?^@t@?x@@|@An@?j@Al@?j@CtAA|@Cv@Cl@EjACv@G~@Er@IlAEr@KpAMpAC\\Kt@E^Ix@SvAAPQfASlAMt@UpAOv@IZGZUbAWhAQp@Qp@y@tCGTwC~Je@zAmJb[Of@iB`G{@vCe@`B_@lAIXIXK\\Md@Oh@Qn@]pAYhAQv@_@~ASbAo@jD[fBQdAQfAObAWnBUlBQbBK~@MtAMtAM`BMdBMfCGhAA`@InCEnBAd@CtBEdC?vB?nC@|A@d@F~DDdBP|FJ~Ch@fQv@pWXhJZbKh@|PHnCx@tX?@NnF`Ctv@dBvl@TxHLbDN~EP|FHtCPhFFnBT~IJbEDpAJ`E?NJvEP`JB|BR~KXlWNvRDrF@xDB~B@vBBxB@xBBlCBbC@hCD~DDlFDpGHpJB|DBlC@pCB|CBjCBrC@lCDlD@dCBxB@~BBpB@`CBfCBhCB|CBnDB`EBfC@pB@dC@jABpCDvDDjHF|IBpDDtDBtEBfDDnEBrDBrDDfFHjKHjMD|DDhFBxEBdDBjCBvDB|CB~CBtDBfDBtCB~CBlDBxCDxDBxC@rB@rA@pA@v@BxB@pB@nBD~C@zBBbC@jB@`ABpC@vBDdEBpEDtFDfEDhFDvEBzC@vCDjEBhCBfCBxBDpBB~ABzAB|ADjBDfBBjBFzBFnBHvCFzBH`CHvBDfBHrBHrCJ`DH|BFrBHlBFnBFtBHjCNnEHjCH`CNxEBv@HfCFbBP`FZzJ`@`MHpCFxBHvBN`ENxEFdBHdCz@fX?Jf@~NPhGNjEHvBRfG\\bLPrEJlDJpDRbFJ`D`@~Mp@bTZ`Jr@dUFzAFrBNrEX`JPnFLjETlH\\vNNfGNtIFbCPvKF|DHlGFdGDpDDnE@vCDnFDfH@lFDdKB~GBtFBlHD|K@xABdJBfGBfIDdJ@xC@pFHjRFrP@pD@rC@vB@tBBpD@rC@vB@xABxA@x@DvABz@DvADxADz@Dz@Dv@FvALtBF|@Fx@JtALtAJvAJz@LtANtANtAPvAFb@Hp@Jv@RrAF^Jv@Lt@TrATtAP`AZbBNt@`@lBh@~Bn@nCPr@Jb@d@bBHZRr@b@zAPj@Rp@\\fATr@Tp@Vr@Vr@Tp@`@fAVr@b@fAr@dB|@rBVl@f@fAt@~Ar@zAh@bAfBxD|@hBt@|AXn@f@dAh@dAt@zA~@pBj@lAt@xAbAtBLXXh@Xl@t@~At@zAz@hBt@|A`@z@z@hBfAzB@B`@x@d@bAh@fAP\\hBvDjCnFj@jAZr@t@|AjB~DbAnBv@zAT`@\\t@`AzBh@rA`@~@Tn@Vr@Vr@Rl@Pj@L^L^ZdAf@nBb@jBZrAVpAVrATnARhAHn@Hh@RxAJt@L|@Hv@T`Bl@xEp@dFb@hDb@hDJx@RvAVnBb@hDd@nDh@bEp@hFrCnTNfARdBVfBn@bFn@bF|@zG|@`Hn@`Fd@lDn@`Fj@hEh@dEj@hEb@jD\\jCVjBL~@d@hDbA|HNdAzBnPf@lD`@jC`@jC`@nCl@hDr@bEVrA\\jBn@dDbBjId@jC^tBZpBLx@L~@NjAJt@Jz@NvAJ~@Fd@H|@Fj@PtBFz@BXFv@B`@LtBHtAHvBF|AD|@Bz@@z@DtABjB@vA@~ABrC@x@@z@D|AB~@DbB@h@DbALpDDh@@^Dx@JpBJbBDj@NjBBf@BXBTDf@NnB`@dEh@zEHn@D`@NbANpAF\\D\\`@hCXpBP`ARhAP`A`@xBNz@^hBNl@\\`BNr@XjAn@lCd@jB\\nAh@nBf@`BTx@h@~At@`CdAxCx@|BtAlDlBxE|@|Bz@zBp@dBx@zBfBbFr@xB`@lATp@J^r@xBJ\\f@dBTr@f@fBp@|Bf@lBbAzDv@~C\\pAXnAt@dDRx@^hBj@hCf@fC`A~ELp@RnAP~@Nv@d@nCZpBTvALx@Lt@RrAJx@RrA^pCJx@L|@TnBb@rDf@pE`@bE\\vDN|ADh@f@lFf@tFPlBf@jFNhBRvBXzC~AzPNbB`ArK|@nJ|@vJFt@x@|In@bH\\tDd@`F`@lE^jDb@nD\\hCPvARrAZnBLv@Lv@Nv@F\\TpAJl@PdAj@`D^nBd@lCTpA\\lBj@dDd@lC|@`Fj@fD^pBVtArErWfAjGrArHxAnIxAnIjAtGbAzFz@|Er@zD^xBbAxF`ApFXfBj@zCvB|LbAzFNx@DXVrAr@dE|@dFdCnNNt@Lv@\\jB^rBz@|ELv@TrAl@fDLr@F`@`@jCTlBJ|@NrAJtALxAJxAFrAJrBHxBLnD@\\LpDLjELtDLpDJnDFzAlAz^H|CHtBHrCHvBNlENjELrDJvDPhFPjFJrCJnCNlFPrEJlDNlEVfIPjFNfEHvCFnC@xA@rB?|A@lC@~@?vA@xC@pB@rC@rD@vBBhGB`F?lA@dBHlWDxKBlHBvCB`KD~KBlFBdF@tD@|A@nD@vB@pC@rBA|@?|@CvAGtCGrBMpC[hGOtCEbAGbAm@vLMhCEv@Ct@eBl]_FjbAEpAAHARCl@q@|M_@lH[vGUtEMxBKrBEz@C~@Cv@EzACxBArBAxB?hF?~D@|I@tY?pE?nI@nF?pH?pH?`J@`M?vH@bJ?hA@nE?X?T?|@Ax@A~@Cz@Az@GjBE`BOnCOdCSpCGv@Ev@SfC_@hF_@`FK|AMzAK~AGlAGz@E|@A^Ez@GnBEfBAp@?p@AzC?vIA`IAxD?D?zDAp@?^?b@@fD?l@?|@?zA?dC?~C?R?rBDhDDpA@`@Df@J|AJ~@NxAj@dE@@FVhA|DLb@ZdAVr@N`@Pd@Zt@Td@Rd@Zj@Zl@LTp@dAXb@TZX^f@p@z@`A\\\\PPRRb@^f@`@b@\\f@\\f@ZNHXN`@TZLh@Vd@PD@f@Pr@TZJbAT|@Pz@Pj@HhAJl@Bp@BP?dF?hGA|EAvC?vPCfA?~F?lC?nDAdDAF?L?R?T?zA?~@@zBAlA@j@C`FAlBAfGAlJCdBAfA?h@?nHAlG?dGA~AAt@?~@@d@?zBBdFJ`@@pCDfFJlBFxEDj@@bA@hINtEHd@@fFF`@@x@BvA@rFJrCDbABbEFtDD|BBbAB`AB^@vXd@lNR`@@d@@zBFzBFtA@vCDfCBhOVhJNbA@tBDrBBt@BV@V@`@Bh@Dh@Ff@Hb@Hj@Jf@Jd@Nh@PB@n@RHDVJh@TXLd@VPJ\\PVP`@Vd@\\HF^ZNLNLVV`@\\x@x@RTj@r@f@n@LRX`@`@n@b@v@^p@Xh@@DZn@?@Vh@Zx@l@bBPj@JZLb@Jb@Nj@F\\J`@H^F\\F^H`@FZD^Hf@Jr@L~@^lCJv@jClRl@fEfBlM^pCHn@Jp@F`@Ln@F\\FVH\\J\\FRJZDRHPRl@N`@Rb@Rd@RZXf@V`@Xb@X^PVLPTXTVXXZZTTPNVRPNPJNJTLXPTL\\LVJVHVHTHXFXF\\H^N~AXdAPbAPzFhApAZx@PxFnArAVnBj@zA^`@HRBRBTBTBTBT@T@T@V?f@@V?l@@`ABbABJ?X@n@?~EHbA@nJPlDDlFFT?R?~@El@Ch@Ej@GXC\\Gp@MXG~@S`@MvAa@f@MtBm@t@WhA[zBo@bAYhAWp@Kd@GjAK~@Ej@Ar@Ap@@h@Bv@Dl@Fp@HhAPlBf@bA\\fBt@rBdAvBhApAl@z@^|@Z|@Vj@Nh@J~@P`AJ|@Fv@@t@B|NRhHHzA@nC?"
                     },
                     "start_location" : {
                        "lat" : 42.9436608,
                        "lng" : -74.39547229999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "167 mi",
                        "value" : 269020
                     },
                     "duration" : {
                        "text" : "2 hours 28 mins",
                        "value" : 8873
                     },
                     "end_location" : {
                        "lat" : 41.6085447,
                        "lng" : -81.4292349
                     },
                     "html_instructions" : "Keep \u003cb\u003eleft\u003c/b\u003e at the fork to stay on \u003cb\u003eI-90 W\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003ePartial toll road\u003c/div\u003e\u003cdiv style=\"font-size:0.9em\"\u003ePassing through Pennsylvania\u003c/div\u003e\u003cdiv style=\"font-size:0.9em\"\u003eEntering Ohio\u003c/div\u003e",
                     "maneuver" : "fork-left",
                     "polyline" : {
                        "points" : "{{mdGpg|_NfB@rAB~@@N?p@@dDDlA@Z?PARAPAv@E\\CPCZEh@GPEXEv@QZGRGh@Ol@QbDgAvC}@vBq@nA[h@Op@Mp@Mn@KtBSNAn@CfAE`IBbJHbGDnABrKLhBBvBDj@Cl@?dADnBD^@N?T?T@R@PBZB`AL\\Fh@Jp@N\\Hz@Tj@Rx@\\h@V|@f@DB`An@XPb@\\l@j@dBrBl@v@\\d@|A~BdAxAjAzBVn@d@lAj@dBb@lA`@lA`AvCX|@f@vA^jApFfPt@|Bl@fBTp@bA~Cl@dBt@~B`@jAl@dBJZlApDVr@Vt@`@fAr@`Br@`BZn@^p@Vh@h@`A\\j@lAjB\\j@PT^f@f@p@h@n@^d@r@v@BBLLdAfAxArAf@`@v@p@NJx@l@x@h@x@f@z@f@h@Xx@b@v@\\n@XTHd@Pj@Rh@PTHTH\\Jt@Pz@Tj@L`@H\\F`AN`ALp@HH@fAJbAHrAHbAFvADxABnA?z@AjBEdFQnAE`BGr@CdBGrBIfCKlAEhAEdBIvAElBIzAErCIhCGhBCpBCxECl@AhCAtD?H?b@?p@@xA@vA@`A@lBBvABnBDtADdCHvAFdCJ~H`@jBNtAH`CRlDZlBP|BTtANtAP`AJ|BZvAR~@Lh@Jj@Jf@LVD~@VZJRFVHt@VZNd@Pr@Z|@d@d@Vv@d@x@h@l@b@ZVRNt@n@fA`Ab@d@TT|@`A`AlAlAbBlBnC|AzBj@z@~@pAl@|@|@pAn@|@l@z@p@~@l@v@`@f@p@x@p@v@`@b@PPbAfAjBdBhAbAvAlAnB~AjBzAhA~@hA~@hA|@zAnAv@n@fElDrC|BxAlA|AnAfA~@RNlFjEzAnAlB~Ar@j@d@`@d@^v@n@fA`APNf@d@\\\\b@b@r@t@p@r@`@d@`@d@p@v@p@z@n@z@lA`B|@rANT\\h@j@`Ah@~@vAfCt@zAbAtBr@~A`@bAd@jAp@fBRj@Nb@Pf@JX\\dAj@jBDJ^nAZdAd@~ArB|GdAfDj@lBv@fC~@zCr@|B`@jA`@lARn@Xv@t@vBdAzCp@fBpAdDhApCx@vBn@~AvAlDhApC`AdC`@`AdArCh@`Bx@bCt@~Bx@nCl@rBRr@ZlAbA|Dt@~CrA|F`@fBr@xCl@hCn@bCv@zCf@hBd@bB^nATt@^lARr@Rp@b@rAf@|Al@fB`@lATp@^fAjBbF^bA`@bAr@hBb@hA\\v@p@`B|@tBlAnCdCjFlBxDZn@Zl@pCnFtB~Dx@~ANXr@tAb@z@`@t@Zn@`ApBf@bApAlCpAlC|AfDr@~A`AvBvAfDXp@LVJVd@jAbB`EVn@Vp@Xn@n@bBXt@Tj@|@zBJZVl@JXJVJVJXJVJXJVJVJXJVJXJXJVVp@JVJXJVJVJXLVJVJXJVJVJVLZJTVn@Xp@Xp@d@fAf@fAPd@R`@Xp@t@~AJVXl@f@dAd@bAZn@l@jAf@`At@xAtAjCdAlBtBrDbBvChCfEbDhFfCdE`DdFvCxEhBvCfBrClAnB~BlDfAbBbAtAlAhBrAjB`AvAx@hAfAzAbArAdBdC`BrB\\b@pAdB^b@bBxBxCtD|BvCdC|CrDzEbBvB~BtCV\\`AnAl@v@pA`Bz@dARR\\f@X^b@f@b@j@fArAX\\xAlBdArA^b@rAfBb@j@zCzDXX~@jAh@j@l@p@t@z@|@bArDlDf@d@zArAb@^jA~@x@p@x@l@jAz@x@h@TPNJRL`@X`@Tz@h@XPnAv@|ClBfF`DpEtCXPt@d@h@\\tFrDRLbBjAbBhApBvAx@j@f@\\jAz@zObLrCtB~AjAzAhAfAx@`At@pFfErCxBfEfDpHfGpGbFnFzEnF`FfBbBb@b@nBlBl@l@`EjExFrGz@|@t@z@`AjAZ`@RVTV`AjA~@jAr@|@NPl@t@LPxCrDFJj@n@~@hA`@f@d@h@p@p@@@xSfTtF~FdCvChDhEhBbCnBvClBzCrCtEhAhBdA`BbBdCxApBl@x@bC~CnB|B~AjBtA~AzBhCdAjA~@lApA`BbAtA~@pArAnBdCtDlHtLzBdExDvG`B`CjCvDnDvElC`DRTbE~EpBzB^d@|AjB~DzEhD|DlBvBdBrBvBdClKbMjIjJtHlJ~MfQpBtCjD`FrC~DnE~GbGjJvDfGzDvGnClEl@|@b@p@x@fAp@~@j@x@tCtDtAbBpAxAhCxCnCzClD~DnEdFrCjD|@fAlBbC|DlFr@fAl@`A|@vAn@bAn@fA`@r@`AdBnA~BrAlCJRrArCd@dAf@hAl@xAtEpL`ErKrDxJlDjJvCtH`@fAdBrEvArDn@`B`AzBd@fAdA|BjAzBr@tAbBxCjF|Iz@tA~@rAlAdBnAbBt@`AZ`@p@z@p@z@p@x@p@|@`@f@pA`BvEhGzAtB|A~BNRzA`ChAhB`@n@x@tAbCjE~AtCfBlDbArBn@rA|@lBrBtE~@zBn@|AhAtCn@dBn@bBnArDnAvDdAhDbAdDlDdL^jAl@bBdAvC|@`CbAhC~ApD|AhD`AlBx@~A^p@LT\\l@d@z@z@xAp@bAl@bAlAjB|@rAp@~@z@lAr@~@rA`BtBjCbBrBxEzFtAbBvHfJtJnLfCzCdH~IX^^`@zBhCTV~OpRdFjGhC~Cp@r@f@l@hBzB`@d@dItJdBtBfBvBpA~ApA`B`CzCdGdI@?RXdDjEpBjCzFvHpHvJvFnHbBzBpAbB`BvBnAbBnBhC`AnApAbBnAbB~@nA`AnA|@jAPTp@|@n@x@n@z@`AnA^f@n@x@z@jAd@l@^d@bAtAzAnBpAdBt@~@h@r@rAdBnAbB`AnA\\b@p@|@nBdCnAbB`AnAr@~@f@n@r@`ApCnDrBjC~@nAn@x@nA~AbArA~ArBj@v@TX|@jA`AnAf@p@h@r@~@nAn@|@b@n@PTd@r@f@v@r@fAj@|@NXdBvC`A`B~@dBvAbCnC~EnBjDhB`DbBxCjArBR\\p@lAZh@\\l@v@vAj@bAfAlBj@bAvAdCZj@fAnB\\l@Zh@Zl@j@dAXj@f@fAf@fAb@dAXp@tAjD|@xBd@lAb@hAn@~A|@xBn@`BXp@z@vB|@zBn@`Bd@jAb@fA|@xBb@hAb@hAb@hAL`@Rh@^jANf@Ld@Tr@Pp@J\\Pt@Pt@Pt@Pv@Px@Hb@Hh@Hb@Jn@TpAD\\Fb@Jp@NrAHx@Hv@Fn@Df@H`AFr@HvADx@FvAFtBDrBDvAB|AFrBBxABtABxA@vA@xA?z@@p[@hIBp\\@hG?jH@bL@hF@lH?hG?|@@xB@vA?x@BhA@l@@h@@n@B|@BZBp@@d@Dp@BZBh@Fz@@XB\\LtAFz@Hx@NtAJz@Jx@DZDXJr@N|@Lx@TtAXtALr@Pv@ZtAPp@\\tAf@fBzAjFtCzJdAnDxHzW~B`IdBbGlElOxA~E`AdD^jATx@x@pCv@nCX~@~@`Dn@vBb@zAb@zAzBvHt@fCpAjEpApEt@fCv@hCh@lBt@hC`@vAh@fB^pAjAxDfBxF`AtCf@vAr@lBVr@r@jBf@lA\\z@Zr@Rd@d@dAZt@l@nAFNt@zA|@lBfCxEjAtBtAdCjArB\\n@t@pAbAfBhBdDh@z@Xj@hArBrA~Bf@|@P\\n@dAt@tAv@rAz@|AdAfB~@`BlAtBl@hAZj@b@v@P\\Xf@hAjCbBxCfApBj@bAdBtCdBvC|@bB`AbBx@|Aj@`Ax@xAhApB`BtCrBpDlDlGtA~Bj@fAh@bAf@`Ah@lAb@bAd@hAfArCVp@b@jAb@fAl@bBn@~Az@xBx@zBjAxC`@dAl@`Bd@hAz@zB|@zBx@vB|@zBtAnDjBzEnCfHlB|E~ErMb@hAx@xBn@bBTn@b@fAl@`Bp@hBv@rB~@bCp@hBbAjC~@bCf@rA\\~@Rh@^~@Xv@b@lAb@fAh@tAf@tA^~@p@hBf@rAfAtCrAjDtBxFRh@FNbArCVr@j@dBt@`C\\jATx@n@`CRv@b@hBZpAp@|C^lBpA|F\\nBf@rDr@bGn@vGT`DTtDVpFl@xL\\~HRrEZzGVnGZxGXjGNvCV|DTzCH|@LtA`@fEvA|MTtBh@fF^pDd@tENrBP~BLvBLvCHdCHlCDtB@pC?jH@`L?bJ@rP?xN@fNA~F@nC?pD@`D@fBFlDHvCHnCR|DFjAJtAFz@Dn@ZrDTvB`@lDTjBXrB`@lCZlBn@hDXtAXtAVfAPv@ZnAPr@Tv@d@fB^nAZfAl@lBZ~@f@vAl@bBp@hBl@vAf@lA~@rB\\p@r@zALT`AnB^p@v@tAz@xApAtBdBfCnAdBb@h@lA|Ab@f@r@z@zB`CdAdAlAjAdCzBhA~@xDpCpA|@~AdAzA`AdBfA~AfA`BbAlBpAjAv@`CbBzCzBd@^TPzAjAx@p@b@^zAlAlAdAB@rBhBtAnAXVl@h@~@|@v@x@x@v@nAnAVVz@z@hBnB~@dAj@l@|@bA\\^^d@TVVXzAfB`AjAp@v@p@t@RV^d@p@t@\\^fApApA|AfBtBdAnAp@v@nAzAdAnAPRp@v@n@v@b@f@h@j@TXd@f@`AbAvA|AdAdAh@h@l@l@XXTVrApAXVfAdAt@p@v@r@v@p@dA~@TRr@n@h@d@\\ZjAbAdA`An@f@~@z@TRz@v@jAbAXXb@^x@v@p@n@j@n@j@n@`@b@h@n@PPb@h@^d@n@x@t@bAh@t@Zd@jAjBlAnBh@`APZZj@j@dAJTDD`@z@Xl@b@~@d@fARf@\\x@LZTl@Zt@N`@L^Pd@JZ@FN`@Rh@FTPh@\\dAXbALb@ZjAPl@Nf@\\vA\\xAH`@FXLn@H`@R`ALr@BJRlALr@V~ABHRxAJz@?DJp@LdAXbCRfBJfAD^Bd@Dd@HbAFt@Dt@F|@@XB^Dx@D~@FdBFlBBr@?RJxCFjBLtDJvDJbEBr@DnABtAF~ABt@Bd@FvAF|@HfAF|@HjALtAHx@N|AFf@Fn@NjAFl@Fd@VbBZnBFVX~AP~@RlAVjAZpAl@bCl@xBd@|AFT\\`AVx@l@hB^fAHPp@fB\\x@j@pA`@z@n@nAd@bAP\\P\\f@z@d@v@^n@V`@f@v@~@rAj@v@NTf@p@`AjAjAtAl@n@fAhAzCtCBDl@t@^f@HJx@fAPRx@dAX^^h@PVX`@f@v@p@fAj@`A^n@h@`Ax@zAR\\R`@NZp@vAf@hATf@h@tAl@zAt@pB`@lAz@jCDNDJTx@HT\\pAPn@FTRx@DPHXBLHZJd@^bBJb@Pt@BJRz@Pr@R~@Rx@ZrAl@jCZrA\\zAT`Ah@rBf@lBn@~B`@tATz@Vz@Tv@Rr@ZdAf@`BjAlDL`@x@`C^bA~@jC`AlCv@zBb@jAr@lBXt@d@tArBxFvB|F|@dChA|C|@dCv@tBfAzCl@~AhA|CXt@jApCdB`E|@pBzAhD`AnBxAtCt@tA`B|C^v@h@bAvAlCjBjDPXx@|AfApBdBjD`AzB`BhDz@xB`AdCpAbDnApD`B~E|@zCj@nBd@dB\\pAf@~ATt@\\nAVz@~@vCbBfFv@xBx@|Bb@jAb@hAb@jAd@nAb@hAp@`Bf@jAjArCt@~AVl@p@zA`AzBxAfDjAnCxAfDd@fAjApCt@~Ar@`B`ArBt@|Al@fA`ApBdApBt@xArAjCdApBx@|Av@vAx@zAfAnB~@xAt@nA|@xAj@bAz@vAjAlBxAbCrCxEnEpHbDxE|@zAh@|@lApBdAfBpAxBtA`CtA~Bp@lArAbCv@rAbAlBz@|Ah@fArAbC|@jBf@fAxC`GXl@t@|At@|A|AbDnAnCdDvHvAdD\\v@b@fAp@bB|ArDd@nAb@dA`@dAp@fBb@jAd@jARh@d@lA`@hATn@d@xAVn@f@rAVv@^bAb@pA^dAl@fB\\dAd@rAf@~AXx@d@xAxApE^`Af@~Ax@`C?@^jA~@`Dx@zCbCxJ`@nB^hB`@pB^nBRpAJn@N~@Nx@RpALx@Lx@VnBRxANnAJt@L|@J~@PlAd@hDRxAFj@^tCXxBPtAZfCd@rD\\fC\\rC\\hCVrBRtARvARtAJr@\\vBZfBXvANx@FZh@`CDNR`A\\tAPt@n@|BTz@^lAPl@Lb@^jA^fAb@nAr@rBbBjEZx@dA~B`B~Cd@z@b@|@r@pAh@fAnBtDh@bAvCzFjBpDpEfJhAbCjAzBp@pAt@vAjCdFt@xAJRp@pAlA`Cd@|@LXZj@f@`ALTh@~@Zl@\\n@b@|@d@~@hAxBl@jAh@dA~@jBl@hAnAdCdApBrAhCbApBfDrGrAfC`BbDdAnBl@hAr@rAl@fAJPhAlBn@bAnEzGTZ`HfJ~JlMvDdFp@z@PTjBbCrAfBr@~@t@bA|B~CrAnBfAbBxA~B`A`BxAlCxAlCdAvB`ArBx@xAf@dA|@xBr@dBfApCx@~BbAxCt@|Bt@bCr@`Cv@vCz@dDb@jBt@bDbAxEdAvE|@~DjAhFhBjIXrAb@nBPv@`@fBl@fCd@nBZjAz@~CbAhDhArDj@bB`@nAVp@Tp@Xp@b@fAnCjHl@zAbEvKrDrJRf@r@hB`AjCh@xAv@zBx@|BpAzDh@`Bh@dBb@vAh@dB^lAd@bBz@tCZlAPn@l@xBl@zBFRb@dBT|@^`BVdA\\xAZvAT~@j@nCZvAx@fD~@hETdAZtA^~Ap@tCPt@XlAfA~EVjA\\xAl@nCVjA^tAl@hCf@vBT~@zBlIhA~Df@fBx@lC^lAh@bBd@tAX`A^fAt@zBr@vBVr@bAvC|@dCf@vAx@vBl@~AhAvCn@`B`AbCp@`Br@bBz@tBz@lB~@vBhAfCtAxCxBvEXj@h@hAp@tAh@dA`B`Dn@lAt@vAh@dAr@pAt@pAp@nAj@bAp@pAj@`Af@z@b@x@Zl@PVn@lAh@bAj@dA|@hBP\\Xn@l@pA`@|@Xp@Xp@Xn@n@~Ap@hB~@hCp@pBl@jBj@hBV|@ZbAb@~Ad@hBd@nBPp@Nr@Pt@Pz@f@`Cf@lC`@xB\\xBPnATzATzARvAVdBXlBRxARtARtAPfAJt@VdBJv@VhBXlBT`BXnBTxAR|Aj@zDPlAJr@Lx@ZzBXlBNdAV~AVhBRvATtATtATrATpAVtAVnATfAT`AXlAPv@Jd@Ld@XjA\\~@\\bAVz@XdA`@lAZfAPd@Lb@Vr@Rl@Ph@L\\Tl@`@fAPd@Rh@`@`Ad@fAVn@\\t@N\\Rb@dAxBn@rA`@t@r@pAz@`BpC`Fb@x@@Bj@~@t@fAZf@lAfBp@fANTfCfEr@rAnBxFpApCh@hAj@pAv@dB`@~@d@jA\\`Ab@jA`@fAXx@\\`A`HtTzAzExB~GTr@\\hAj@bBn@hBv@xBtAjDf@hA|AhDrAjClAxBl@fAtBhDlAjBlBlCbBxBfC~C|CzDr@|@fAtAvCjD`FnFrB`CX\\hArAtBjCbBpBdBrB`BpBfBvBbCxC~@fAlBzBJLnAxAvAfBv@~@xCpDhC|CxCzDhBxBp@t@f@h@\\`@rAvAfAfAhAdAd@^^\\ZVLJ^XlA|@h@\\f@\\p@b@VLpAp@tAn@PJdBr@pCbAzBp@pDfAjAZf@JhAXhEjAZJ|@VlGvAhA\\dBh@f@Pf@NXF\\Jd@N~@Xp@VVJXNZLjAp@h@Xl@^vCjBbCbBzApArArAr@l@b@b@bAfAz@dAf@p@rAhBdCjDhBhCjD|ExAxB|BbDjAdBl@z@l@x@l@z@~@pAjAdB\\f@l@|@jBjCn@z@|@pA`@l@RZd@n@\\d@V^TZl@|@l@x@n@|@`@j@j@z@l@x@^j@n@z@n@~@jA`BxAvBjA`BlAfBlAdB~@pAjAbBzB`D|@pA^h@j@x@|@lAl@z@|@pAnAhBxAtBjA`B~@rAx@jARX~@tAjA~An@~@|@pA~@pAr@`Ar@dAb@l@`@j@l@z@^j@\\f@p@~@l@z@l@|@^f@n@|@^f@l@z@l@v@v@bApA~A~@fA`@d@p@t@tAzAdAhAr@v@dAfAr@x@hBlBtAzAtAzA`AhAfAhAv@z@|@~@pAvAvAzA`AfAxAbBlAzA`AlA`AnA^f@n@z@~@nA|AvB~@pAl@z@NRbCdDp@~@jA~A|DnFrGzIpG|IzBzChClDrDbFlFdHLRHLrEfGb@j@|AhBb@f@h@j@j@l@hAjAh@f@~@|@xClChA~@dGnF~IjInFjFhFnE`BrAfCdCrAxA~BzCnBrCxAdCjBjD~AbDh@lAbAnCz@hCn@pBt@nCl@~B^`Bj@nCbB~HbHd\\^`Br@hDzP|w@xC~M?Bp@hCp@dC|@`DRp@~@vCv@`C`ArCf@xAvBbGlEhMrGzQ~BxGr@pBvA|DzBrGfA|CjA`Dh@fBdBzE`S`k@jDxJ`@hA|CvIzGjRpCdIr@tBn@fBzHvThClH|AjEhGbQpC`IhCnH|IhWrBzFfGxP|CxIjB`FtAjDxBjFtBfFnC|GrA~CFLvFjNz@vBdAtChB`FjCjHfIfTjCxFhAnCtAfDdB|D`AvBnAjC|A`DbApBbApBh@`Ax@zAv@vAx@xAr@lAhDfGfElHnLpSjD`GtChF^l@fF|IrA~Bj@`AlC~EhHhM`BtCTb@z@vAx@zA`BtChApBtA`ChApB|@xAj@bAf@~@b@t@d@x@p@hAj@bAh@~@j@dAl@fAl@dAj@`Al@dAl@dA^p@`@r@`@r@b@t@`@r@f@z@`@p@j@bAh@`Aj@`Aj@bAj@`Ax@vAn@fA`AdBb@t@r@nAb@t@b@x@h@`A\\p@Zl@^p@Zp@Xj@Vh@b@`Af@dAZt@d@dAf@jAb@fAh@tAh@rAb@jAn@dBp@fBh@rAf@tAz@|Bv@rBf@pAb@hAb@lAz@xBv@rBvEbMx@vBPd@^`AVp@Zz@Xr@\\|@Xt@`@hAVn@Xt@d@lATl@HRVl@Xp@Xp@Xn@Vl@Zp@Vl@t@|Ax@bBh@dAFLv@xAjAxBt@pAp@dAh@|@fBpC|AzBDFfA~A^j@fFzHfEpGjBrCbKpOhDdFxCrEzBhD|@pA|AzBnCbEv@jAlDjFfFxHZd@jAfB~A~BjAhB|A~BzBfDtAvBl@~@\\j@pArB~B|DpCxE^r@zCrFnA`CbAnBbDxGxBvEf@bAf@jAx@dBr@~ApAtC`CfF~BfFtAzCpBjEj@pAxA`Dt@~Al@pA`@~@jAfCNZtBrEnCdG|DvIzCtGhDtHbHlOvBtEtBtEhB~DLVlAnC|AdDr@~Aj@nAXj@`ClFr@`BHRtAlDBDlAfDVp@bA|ChClIr@fCt@vCh@pBvAlFvBhIpAfFxAtFtAjFz@`DbBrG\\pAPn@ZrAbAvD\\pAnE`Qz@~Cn@dCRr@ZnAbAzDJ\\b@bBn@bCx@~CZnA\\nARv@ZjA\\nA\\rA`AxDd@dBr@`Cl@rBb@vAVt@HXJXHVJXHXJVJXHXJVJXJVJXTn@Vr@Vp@JZJVHVJTHVLXJXHVJXJVJXJVJXJVJXJVHXJVJZJTJVJXTp@Zz@FLJVJXJXHVJXJVFNDLXt@~DvKdBxE^`ARh@Vp@Tn@Vp@Vp@Tn@Vr@`@fAx@|BpAjD`CrGfAzCvF|NvGtQrApDxBbG|BvG`BjEbJzVRd@zAbEDJr@nBn@`BfAtCj@|A`@jAj@`B`AvCTt@HXHXNd@l@rBJZFVHXHZPp@Pn@J\\b@bBH\\FZHXFXHXFZPt@Nt@FXHXFZFZFZNr@FZFXFZFZDXFZFZDXFZFZLv@FZDZFXD\\DZLt@Lv@DZDZD\\DZJv@Jv@Jv@DZJv@NtAHv@BZDXBZDZB\\DZBZB\\BZDZBZBZB\\B\\BZHz@Dv@Fx@Dx@Fv@Dx@Dx@@ZB\\@^BZ@XB\\@ZB\\@ZB\\@\\BZ@^BX@\\BZ@ZBZ@\\B^@ZBZDx@Dx@FtAJtB@ZHtAFtAB`@HpBBXBv@B^B^@XBXLpCRbED`AHtAFtAHxAD`ANdCHtBRfEPlDRlEHtABp@RrDT|EPvDHtBPjDPlDJpBNpCHvA@ZDv@@ZHxABx@Dz@HrARjEVfFNhDHvADx@Dv@Dx@B\\B\\BX@\\BZBZB\\BZBZBZBZB\\BZB\\DZB\\BZBZB\\Hv@B^BZBZD\\@H@PFv@LtATlCRlCNxAlBpUZtDnA`OnAhOd@bGN~Ad@|FfAtMv@`Jp@hIB^fBhT^lE|@fK`@fFXjDRtBLvAJz@Fp@PbBLhAHn@Jr@TnBTzAXlBRpAPhALv@VtAZfBj@tCXvAR|@Nt@ZtAXhAf@tBTz@Tz@d@dBj@rBV|@l@jBvLt_@`BdFdCzHpA~DhBzFTp@p@vBFT|@pCt@|BpA`EvDtLlBfGv@|Bn@nBh@dB|ErOpA~Dn@lBhApD`BpEfDnKJXDRFTHPFRJTz@pCrAdEn@nBb@vAn@lB~AbF|@tCtDjLxAtEjAnDlD|Kx@hCjAbEr@zBdHrT\\jA|A|Eb@pAlAxDnEfNr@xBhCfI`AzC~@vCdDbK\\hAf@zA|Vtw@hFhPdFzOf@|AdBtFpElNzBfHvBjH~FjRb@xATt@HXL\\~C`KzAhFv@fCv@dCjDbLlErNb@xAn@vBb@rAdDfKtAvEdCbIjDbL`BlFvEpOtIdYlCvI|DzM^rA\\nAhDnMvC`LbBnGhCvJbD~LnAxEz@fDtAhFfEfP|D`OvBbI~CxLlApExBlIhF|R`ArDf@dBb@bBj@|BbBjGvDvNdFlRxCbLhAnEb@`Bb@`B^pApCjK~@rD|A`GrAbFZrAf@bCx@lE`@rCPpAR~AL~ARpBLlBNjCVlH`@bP^lMHjD?Rh@rQXbLJrDBhA\\fM\\vLFjCBx@DlABbANrFVbIF~CFz@Hv@RdHz@l[ThHHxCjArc@JjD@^BdAF|BDpBBx@D|B@|@?fA@nB?`I?`i@AzOAn`@?vB?f@?`D?lE?xWAp@?^?`@?fJ?lA?lC?|@?fD?dQApG?tH?~I?^?pC?tD?~C?h@?zJ?~HA|K?vU?nC?hF?pB?fGAtD@jDAlD?pC?nC?lF?bG?jD?dH?lE?nE?~I?bF?lDAfH?rC?pB?rB?vA?tB?pB?tC?fA?fA@z@@\\?ZBz@@\\Dv@Fz@Dv@Hx@D\\Hp@PvAHj@Jf@DTF\\FXXlAH^Rr@HXPn@Tp@Vr@b@hAdAnCjAxCrOr`@hCxGnAdDp@bBl@~ATl@n@fBx@tBx@zBx@xBp@hBh@pAv@rBh@vA`@`At@lBv@lBr@hBt@jBn@|Az@|Bz@tBj@vAp@fBbAfC|@|B~@`ClB`Fh@rAh@tAnBbFHRTl@Vj@f@rAjEzKvBpFt@nB|AxDfBpE~@~BZx@Nb@Vl@Vn@b@hA`@~@L^j@tAr@jBp@bBv@rBj@vAl@|Ab@hAj@|Af@|A`@hA`@lA^lARn@Pf@Pl@Ld@b@xATv@^vAV~@V`A\\tAVbABPVfAd@pBR~@RdALn@VpAFTLx@bAtFTpAFb@j@`Dn@xDh@`Dt@fE@Dx@~E`BrJ|@hFp@|DlB|Kx@xEfEpVPhA^tB^tB^~BTlAN~@@BZlB\\nB`@`C^rB\\rBX`Br@~Dp@~D\\lBZlBj@dDd@jCz@hFjAxG~@pFDZX`BVxAXbBPbARdAN|@ZfBPbAPhAZfBr@bERjATrAH`@PbARnA`@|BPfAXzARnAVrAXxATlAXtAVpAZtAZxAXlAn@fCv@vCPp@J\\`@vAj@lB`@vA~@zC^pAX`AZbAZfANd@Lb@ZfAX`A\\jA\\dAFTFPHVVbAPj@\\dARp@Ld@L`@FTV|@`A`DLb@L`@j@rBh@bB\\nAl@pB^jAZdA\\jAp@|B`@pATr@Pj@b@~At@fCd@~A\\jAX~@j@lBzAdFj@jBTv@Vz@Vx@DP\\fAHXRp@Tx@f@dBTr@Pn@Pj@Rt@Rl@Tv@X`AJ\\|@zCf@bBz@vC^lAJ^^jAj@lBj@nB\\hAz@tC\\lAZbAb@vAd@~AX`Ad@`BTr@pD~LxC|JTt@zD~M~@zCf@~Aj@lBh@hBf@dB^lAr@bCj@jBt@hCx@pCh@hB~@|C|@vC|AnF^jAbAlDVz@^lAn@zBd@|AxA|E\\fAj@nB~@|CX|@xArEDLjAdDr@xBXv@d@lAj@xAp@fBbAfCr@hB~@zB~@xBDLj@rAd@dAz@dBdAbCf@dA`ArB`@z@r@vA~@fBbAtBn@jAxBxDbBzCxAfCpBdDfAhB~CxEHJlAhBh@x@d@r@f@t@\\f@x@jAbArAxAjB`@f@\\`@TZVZ^d@t@~@n@v@p@v@pA~AxAbBx@|@hAnAr@v@zA~AfAjApAvAr@v@z@~@d@f@|@~@nArAhAnApCvC|CfDnCvCvC~CvA|ATTtC~CjAnAnBtBd@f@dDpDzA~AvB~BnFzFfAjAjAnAjAnAn@r@hErEx@~@|@`AzB`Cf@h@d@f@n@r@~@bA\\^b@f@f@j@d@j@^d@n@t@\\d@b@f@n@x@^h@h@r@r@bA`@h@j@|@f@t@h@x@h@z@h@|@z@vAz@xAz@xAbAnBj@fA\\p@b@z@t@|Ah@jAb@bAb@~@\\v@Vn@n@|Al@xAXv@Zx@d@lAf@xATn@Xv@Rn@Z`AZ`AX|@d@zA`@tAx@xCt@tCb@lBh@vBbAjET`ANj@XnAXlAb@hBf@vB`@dBf@xB^vAd@jBr@zCTz@Pp@Tz@Pl@ZlARl@Pj@d@`B~@rChBpFPd@h@vAb@lAn@`Bd@hAd@fA`@|@^|@Xl@p@vAlBtDrApC`@z@`@v@Xf@pAvB`@p@n@fAbA~ADJ|C~Ev@pAd@t@`ChEt@xAJRLTt@xA`@x@p@vAVj@d@bAp@|AJRp@`B\\x@Vn@b@jA`@dAb@lA~@hCXv@Nf@\\bAb@vAPh@j@lBb@zAf@hBd@fB`@`B`@~Ab@hBXpAn@vCNx@VlAb@`Cn@pDZtBF`@ZrB`@nCb@pDX`CLhAT~BVtCRzBZtDXpELnBL~CDfADnA@JDfBBf@FjDDjBB~B@dB@zB?bC?lB?`C?lB?jC?zB?nA?hB?~B?lA?l@A|D?vE?xVAlF?hC?dA?rA?|A?Z?tC?lA?~E?tF?vA?vA?tEAlB?jB?nCBzB@t@@fADfADbADx@Dh@@VD`@J`BRjB?BFd@Fb@LdALv@Lx@PbATjATdATfAFVJ^b@~ARp@Rn@Vt@Rj@Rh@j@xATh@Rb@v@`BZp@Zj@R\\\\j@r@hAV`@Zf@n@~@\\f@NTl@z@l@~@l@~@h@x@j@z@RX\\h@\\h@\\f@\\j@l@|@zBfDr@dAd@r@l@|@j@|@\\h@^j@l@|@j@|@jAfB^h@j@|@l@|@l@~@jBpCj@|@hCzDvCnExAxBjAdBpGvJlBtCBFv@jA\\f@lAhBj@|@t@jAp@fAh@|@jAlBhApBbDbGrAfC`ApBdAtB|Op\\nHpOpC|F~J~SfEzIf@`AlAhCvBpEvBlEjA~BRb@Td@vBlEhBvDxAzCJTj@lAbApBbA|Bv@`Bv@`BdH`OrMhXt@bBxGlN|BxEp@`B|BrEdAvB~AbD|A`DrC`GdCfFtBnEhBvDh@dAbCfFVh@nAjCh@fAvBnEr@xAdAzBVf@r@xA~CvGbAtB`@z@dItP`ApBd@fAf@dAVl@jAnC~A`EdArCx@|B`AvCTp@^lAd@~Al@pBd@bB\\nAZlA^xA^~A`@hBj@fCn@`Dd@dCd@hCTpAf@dDZrB\\dCPtA`@hDNtARpBZfDH|@VhDJrAFz@LrBLrBFtAHtBHpBDfA@j@DtAHhD^~TDrB@h@DdCLdHDlCDpCBxABrABlAD~B@FF~DLpHF|CFpCL|HHjFHnEFlDBtALhHx@`g@D`BHvFZpQX|OJ~F?`@ZfQBfBFdDFrF\\v^F~F@vBB~@@~APtQ@~@BpCDdFH~HHjHBpDDxDXxYLzMJfJJfLFbFBzBFpGJnKJpKJjLB~BBxA@zAB|BBzBDrEDvCFtCFpCHtCJvBDlAFhARtDPvCPvBPvBL|AXtCNxATrBRbBBRPvARzARtAHn@FZZxBXbBF^PbA^pBf@tClC~Nl@hDl@pDLv@Lx@Jp@Jt@DVFb@ZbCXjCn@hGTdCH|@H|@D^HdARlCHlALrBBf@Dx@FpAFrADx@D`ADpABp@DfBFlCd@`Xd@rXt@dc@b@zWl@r\\@`ABrABvABv@@j@DbBFzAB~@@^Bf@D`AJxBLrBBf@Dn@JdBHjAHfAH|@HbAJrARjBH|@XjCLnAHj@Ff@Hl@DZNlAJr@NfAJx@Jj@Ff@TpALz@Lr@Lv@Lp@RfA^lBh@lCTbADRLj@ZvAPr@Pt@VdALf@Rv@Lb@z@bD`@vAbBzFb@xANf@r@`Cv@hCh@hBzAhFfAtDhBhGz@vCfBfGpB|GRn@v@jCf@dBpAlEfAtD|B~HnChJr@~B|@|Cr@`Ct@bCRr@zBxHr@bCfBdGHVpCnJp@`ChAvDVv@?@Pj@vE|Oh@nBpB|GrB~G|@|CpCjJf@fB|@zCt@bChAxD~@bDPj@b@zAl@rBtAvEn@tBj@nBd@~ArAnE`@vAd@|A^hAb@pAb@nAL^h@zA^`A\\`AZx@^~@Xn@LXJVLVJXXj@l@nATd@Xj@tAhCx@xA^l@l@bAdAhBxDrGvDtGnCtE|AhCz@xAx@tAz@vAXh@^j@j@`A|@vAxA~BdC~DvDbGfDhFjAjBb@r@zB|DP`@b@v@t@zAbArBZp@t@~ALVJVLV\\t@`@|@b@fAVj@L\\JVLXTp@n@`BXt@`ArCVt@JVJZDLPh@ZfATp@J\\HVHXJZHVHXPn@J\\f@hBRz@ZhAFZVfA^~APr@FXFTBHFZDTR|@FVLl@H`@FXFZNv@Np@F^Jf@^xBFZLr@f@lDRpAJv@Lz@Jt@VrBLfAFl@Ht@LfADf@Jz@H|@B\\BXJbAFv@Fv@Dp@HbALlBVvDT`DF|@Ft@XjDNdBHnAVhDZfEFx@?JHfAHlAHjADf@@ZJpAFz@Fv@XhEJtAPlCJvAVpDf@hHZrERrCJpADz@VbDFz@HhAN~AJ`ALnAFp@VrBHx@VlB^jCF\\RpAZhBTpAVvALp@F\\XnAf@~BXpAFTn@bCn@bCTx@XbA`@nAt@`CfAzCb@nAn@bBVr@d@fAXr@r@bBXl@LZXl@t@|ANZVd@l@lAj@hANXt@xAjA|BHNnAdCt@zAn@jAx@`BPXdArBr@xAfAtB`B`Dr@tA\\l@t@zAx@~AbAlBXj@fAxBl@hAHNf@bAHNl@hAZn@pBxDTd@j@dAp@rA^v@d@`A`@t@p@rAt@tA`AlB\\p@v@xAbAnBbArB`CpEpAdCbApBj@hAfC~EhAzBxArC`AlBbBbDt@xA`FtJpBxDr@tAjBrDnBtDbApB^r@b@|@Vf@fAvB`B|CjBtDbBbDbAnBVh@R`@JRjBlDjErI~CjGh@dALPXj@NZlBtD|CdGhBjD|@hBhI~O~DxHhBpDv@zA`B|Cr@xAdArBnAhChAfCt@~Ad@fAZt@t@hB~@bC|@bCt@vBJZd@rAp@xB^nA|BtHbCfIxDnMlFnQl@jBn@vBb@rAd@~Ar@|B^pAr@fCp@tBnChJjBvG|@vCRp@Rp@rBtG^lAvBfHv@jCh@dBpAhE`@lAfApD`BbFjApDb@pArBjGhBlFDJTt@l@bBlBxFrB|FxBpGdB`FnApDRj@^hAXx@Xx@HXbArCpCdIhDvJrDpKzCxI`DjJhBhF|@hCnBxF`@jApCdIp@lB\\`AlQbh@hA`DbB`FX|@n@tBDNVv@z@bDJZd@hBp@fCZpAd@nB`@jBj@hCVpAHd@DRTnA\\lB\\nBTzAJj@XnBRrAVpBNjAJ|@\\`D@JRjBLtAPpBLrANrBLpBJzAJnBHvAFxAFlAFvADvABdA@^DrA@z@BvABtABrB@z@?vA@vA?|@?rAAvA?x@Ax@A|@ArAAx@?|@CrAA|@AtAAtACvA?x@CvAAx@AtAAz@?r@ClAA|@?x@Av@Az@Ax@A|@Ax@ApAAz@A|@?PAb@?z@CtBCrB?x@ApD@tH@bABvADlDJlDDtA@`@Bv@LjDJtBNpCPpC^fF\\~EPhCRjCz@|Ld@rGTxCXlEJjAF`A`AvLb@dGhBhWb@rGNxBf@fHj@|H`ArN~@nMjArPXnDn@|IZ~DPjBLvARnBp@vFf@vDh@tDz@bFfAdGJn@VlAb@pB^dBf@vBPt@Pp@`@zAvAjFb@|Ah@bBxAtElAlD`AhCf@tA|AdEhA~Cd@pAfDzIfDbJpAlDn@|Az@vB`@`Av@fBh@pAt@|AhA~Bh@hAvAjCbAjBz@|ApFtJjAvBfAjBxErIzJjQFHJPP\\~D`H`Wdd@xB|D`CjE\\j@?@h@|@lG~KjE|H^p@`@r@v@tAhAtBfJfQhJdQh@bAh@bAvEvIr@pAhAtBx@`Bd@`AlAbCr@rA`AlBbAlBp@lAjAxB`@n@PVJLTV"
                     },
                     "start_location" : {
                        "lat" : 42.8385408,
                        "lng" : -78.79304809999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "1.3 mi",
                        "value" : 2026
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 69
                     },
                     "end_location" : {
                        "lat" : 41.5955914,
                        "lng" : -81.44594859999999
                     },
                     "html_instructions" : "Keep \u003cb\u003eright\u003c/b\u003e at the fork to stay on \u003cb\u003eI-90 W\u003c/b\u003e, follow signs for \u003cb\u003eI-271 S\u003c/b\u003e/\u003cb\u003eCleveland\u003c/b\u003e",
                     "maneuver" : "fork-right",
                     "polyline" : {
                        "points" : "kt}|Ftc_pN@T@F@D@D@DBBBFXb@Xd@Zl@Td@Vb@R`@xArCxDjHt@xAd@bAh@fAjBpD|@bBpCnFj@fAdApBvB|Dl@dAbAdBLRXf@\\f@Xd@rAlBxAlBfAvA^b@z@`AdBhB\\^tDnDt@l@ZXfBtAtBzAxBtA~@h@t@`@z@d@"
                     },
                     "start_location" : {
                        "lat" : 41.6085447,
                        "lng" : -81.4292349
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "4.9 mi",
                        "value" : 7867
                     },
                     "duration" : {
                        "text" : "5 mins",
                        "value" : 284
                     },
                     "end_location" : {
                        "lat" : 41.5255979,
                        "lng" : -81.44549309999999
                     },
                     "html_instructions" : "Keep \u003cb\u003eleft\u003c/b\u003e at the fork to continue on \u003cb\u003eI-271 S\u003c/b\u003e",
                     "maneuver" : "fork-left",
                     "polyline" : {
                        "points" : "mc{|FdlbpNfClAdAf@rAj@vBx@hCz@bBb@xA^xA\\\\Fj@Jp@LfAP`AN`@Dh@Fp@Hp@F`@D~@Hx@DV@x@D|@BvABtC@R@j@@zAA`DGH?RAfDKlHSlDIpAEdISzO_@nJUdACjJUxCIfDGpCCb@ArA?~A?|@@`B@T@rCFpCH~ENvEL|@D|A@b@@bCFb@BbEJbBDjCHbIRlEL|FNnM^jHVjCHjBFnDNnDLfEPtUz@zGTtDLl@BrEN~BDpBB`B@vBAlAAd@CJ?H?f@Ct@CvAGhBIvBO|BO|BU`CYVEd@C`@CbDm@tCg@ZIpBc@rA]jBe@j@Qz@Wp@QpBm@|Bw@vDwAjMwEb@Qr@U"
                     },
                     "start_location" : {
                        "lat" : 41.5955914,
                        "lng" : -81.44594859999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "1.1 mi",
                        "value" : 1744
                     },
                     "duration" : {
                        "text" : "3 mins",
                        "value" : 165
                     },
                     "end_location" : {
                        "lat" : 41.5201171,
                        "lng" : -81.4387086
                     },
                     "html_instructions" : "Take exit \u003cb\u003e34\u003c/b\u003e to merge onto \u003cb\u003eUS-322 E\u003c/b\u003e/\u003cb\u003eMayfield Rd\u003c/b\u003e",
                     "maneuver" : "ramp-right",
                     "polyline" : {
                        "points" : "_nm|FhibpNJDB?D?DAF?RE\\EjBO\\El@E|@It@Ej@Cl@Ch@Cv@?r@@T?X@\\Bj@B^Bn@Fv@H`@Dh@H^H`@Jj@Lj@NxAd@ZRLJPLRNLJJJHFFHDFHJDHDHBHDLBJ@JBJ?H@J?N?LALCLCJCJCFCHEFILEFCBCDEBIFGBEBE@GBG?I@G?G?EAGAIAGAKCKCMEGAGCGCCCEEGGU_@AkS?uA?{G?_@?aD?}DMq@?m@Aw@?yD"
                     },
                     "start_location" : {
                        "lat" : 41.5255979,
                        "lng" : -81.44549309999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.8 mi",
                        "value" : 1260
                     },
                     "duration" : {
                        "text" : "2 mins",
                        "value" : 116
                     },
                     "end_location" : {
                        "lat" : 41.5088397,
                        "lng" : -81.438801
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eSom Center Rd\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : {
                        "points" : "wkl|F|~`pNxBCtAAlCAR?|@AF?zB?`HCtCAbA?`b@OTHHFHFFFJN"
                     },
                     "start_location" : {
                        "lat" : 41.5201171,
                        "lng" : -81.4387086
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "3.8 mi",
                        "value" : 6194
                     },
                     "duration" : {
                        "text" : "8 mins",
                        "value" : 458
                     },
                     "end_location" : {
                        "lat" : 41.454501,
                        "lng" : -81.4432252
                     },
                     "html_instructions" : "At the traffic circle, take the \u003cb\u003e3rd\u003c/b\u003e exit and stay on \u003cb\u003eSom Center Rd\u003c/b\u003e",
                     "maneuver" : "roundabout-right",
                     "polyline" : {
                        "points" : "gej|Fn_apNDNBFBFBDDDBDDDBBFBDBD@LDJ?B?B?B?DAB?@AB?HCBCDABCBCFGFIDKDIBMDUXM^QlEAhDAx]OpEA|EC~CA|GClBAdE?x@AxGApB?hBA`A?`A?rCApBArAAlBAZ?rFChB?vBArA?bBAtCAhD?`EC`F?fVEtC?p@AlC@lEAnA?dDAlB@pACdA?z@?nA@|@@~@?rA?dB@`A@t@?`BAzBAnC?pMAdB?f@@p@@pA@tABt@DR@PBVD^Fd@J\\HXH`@JXLZJZNTJXLXPb@Xd@XfBlAr@b@|@d@x@`@bBb@|@L\\B`@B`@@j@?lEAN?T@R@RBXDNBLBRFTF\\LPHNHPJJHRLJHHJTRFDHJV\\fB`CHT^f@b@j@X`@RXJJHLLJPP"
                     },
                     "start_location" : {
                        "lat" : 41.5088397,
                        "lng" : -81.438801
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "2.9 mi",
                        "value" : 4643
                     },
                     "duration" : {
                        "text" : "5 mins",
                        "value" : 286
                     },
                     "end_location" : {
                        "lat" : 41.4320424,
                        "lng" : -81.39949109999999
                     },
                     "html_instructions" : "Turn \u003cb\u003eleft\u003c/b\u003e onto \u003cb\u003eChagrin Blvd\u003c/b\u003e",
                     "maneuver" : "turn-left",
                     "polyline" : {
                        "points" : "sq_|Fd{apNJDFQlAyDr@aC?Mr@uBxBeHtJ}ZdDgKf@_BdByFtCiJx@iCbCwHTw@vCgJ~@{Cd@{AlAwDX{@`BmFDKJ[FUnA}D`A_DlC{IL]BIDKFOJ[P_@Zo@DIFMFKBEHOBENS|@qArBqChBcCV_@N_@Pc@Ha@^cBPy@hCkMbAcFd@eC`A{EF[F[hAeGDUBQBSBU@UBU@S?QF{BFwB@a@@S@QBKBMBKDIDK^k@pByC`@m@PUPMHINKHGLELCPGn@G|He@t@EPATC\\Ej@M^KlFyA\\KNENKJGLKHKLS\\q@l@qAN]FWFSJc@"
                     },
                     "start_location" : {
                        "lat" : 41.454501,
                        "lng" : -81.4432252
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.4 mi",
                        "value" : 616
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 62
                     },
                     "end_location" : {
                        "lat" : 41.4323636,
                        "lng" : -81.3926343
                     },
                     "html_instructions" : "Continue onto \u003cb\u003eW Orange St\u003c/b\u003e",
                     "polyline" : {
                        "points" : "ge{{FxiyoNLyBL_BB]BMFa@H[DON]Tg@Pa@FKJYHYDY@W@SAa@EYUwCKw@Ie@mA{EWiAOi@Qs@_@cB"
                     },
                     "start_location" : {
                        "lat" : 41.4320424,
                        "lng" : -81.39949109999999
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.1 mi",
                        "value" : 153
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 34
                     },
                     "end_location" : {
                        "lat" : 41.4311157,
                        "lng" : -81.3918637
                     },
                     "html_instructions" : "Turn \u003cb\u003eright\u003c/b\u003e onto \u003cb\u003eN Main St\u003c/b\u003e",
                     "maneuver" : "turn-right",
                     "polyline" : {
                        "points" : "gg{{F|~woNj@YvAu@RKj@[r@a@"
                     },
                     "start_location" : {
                        "lat" : 41.4323636,
                        "lng" : -81.3926343
                     },
                     "travel_mode" : "DRIVING"
                  },
                  {
                     "distance" : {
                        "text" : "0.1 mi",
                        "value" : 191
                     },
                     "duration" : {
                        "text" : "1 min",
                        "value" : 30
                     },
                     "end_location" : {
                        "lat" : 41.4318382,
                        "lng" : -81.3897891
                     },
                     "html_instructions" : "Turn \u003cb\u003eleft\u003c/b\u003e onto \u003cb\u003eBell St\u003c/b\u003e\u003cdiv style=\"font-size:0.9em\"\u003eDestination will be on the left\u003c/div\u003e",
                     "maneuver" : "turn-left",
                     "polyline" : {
                        "points" : "o_{{FbzwoNWeAWcAcAaESy@GW"
                     },
                     "start_location" : {
                        "lat" : 41.4311157,
                        "lng" : -81.3918637
                     },
                     "travel_mode" : "DRIVING"
                  }
               ],
               "traffic_speed_entry" : [],
               "via_waypoint" : []
            }
         ],
         "overview_polyline" : {
            "points" : "_x_aGnvguL|j@crAdnBnh@bl@~p@t~@b`B~fDncB|vB|aAol@`M|lBjbK`xAj~Ep`AlgGtfCp`My]jyArFdeF}qCdxHwuBb~Dw]h_Fp|AtpGsbAluEl`@dhDdiA~eDxXr}D_uAdvG`c@bvNoc@j_IdDtkCrnAjdClM`nElm@`nDdb@l{EqyAlbHwm@d~Mmz@dwKqxB~{DitEhsFqoAzoDdKdwCpLhbDmy@rpCqQz~Dm}@rxBckE|}Eg_AxfEsCxnE~LjhJec@~oGk^~{DiwBjbAkuDbzJu|@bhCqnAjbB}dAdmA}AfcCujD~sHidDh|AmxEf`K{NfxGsbA|dGgeCtdN}`E{g@cnE`e@grHyu@s_H|oKytB|DofAbz@ysEhxI}{C|vG_sAprGq|AtuBq_C~PstBmr@}{A`aAahCrmCieC`pF}bFvdXs}@nvU_hAfbHtp@foDrtFjiJxk@p_I}iAxnGkRb}EgkCddDys@ns@mkDdsBgmC~oDc@liE}c@bgFmpAbuGkq@lyBzLxxB`VxfCjg@poFuv@rvFm]pzO_sBpfFmsAdjAemEzeJayArxEuyAxiIctCrsMxv@|}Dx@`_HdYfwDgYjhFo_@fgFfQ|zM~]hpIfHfvD|u@z|Dno@jnEbr@pvHfq@b}CgJzeCyNbeIhMh|UkKdgVbKrpP_nCj}HUnaFfs@jaGtgB|zEt^xqRr|Dzt`@doF~nPf}DtnO`_BhuI|dAvqNgCl~Fz^btEsBl{Des@b|E__AxtGzBrfL_f@dcT_vBne\\wsAtoEcjA~dIosCxtNpP`zQBjdKdv@f}Ljf@tnNlD`nO`f@psPxt@tbG}k@tvFfXnaOfh@fzW`ShhHtuAd_Dx~AhoMtcD|cRtGvjXhA|yDpsDfZ~oFvNll@bqBh~Fbd@dmCvWvyAtyBp~DnHp~BvvBd{D|{J|gG~sHxaFdtFndGrbJ|lJ`zNvsBhcD|d@xcF|jAj~FxuBjjEbhBtyEhj@lkKhdFfdGroAlzFnpDnxI`cMtvZnyDd`L|l@x~CtmCldF~rCjmBfyBf~Cf|CzwDnpGh`QzgGznMl|Dx`HnxBhyGbvBdrGh[~vFngBlaKrkEzfNb~BlqIf^rpEnGdkOzvCzbLx_CbsKxeBrpFj}CjxDf`DrxHhPp`G`~@zqBf_F~tJvbA~`Gxx@nmXx{DdmM|zAjmH`kFxdL`jDfmKlW~eDbe@huIfcE~zIdwBvfC`fHtHpqCwWvBuSrfA{QjtA{CnnErDhc@xL~`Ac|Bxq@oxBr`@kkA"
         },
         "summary" : "I-90 W",
         "warnings" : [],
         "waypoint_order" : []
      }
   ],
   "status" : "OK"
}
```