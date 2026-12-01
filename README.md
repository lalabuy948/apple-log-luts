# Apple Log LUTs

3D LUTs for iPhone Apple Log and Apple Log 2 footage. All files are 65 x 65 x 65 point `.cube` files made with DaVinci Resolve 20.

- `Apple Log/`: conversions, camera looks, cinematic looks and film looks for Apple Log.
- `Apple Log 2/`: conversions, camera looks, cinematic looks and film looks for Apple Log 2.

Each camera look converts Apple Log to the log format of that camera, then applies the Rec.709 LUT from the camera maker.

## Apple Log 2 frame grabs

One frame for each Apple Log 2 LUT, grabbed from an iPhone in CyanCamera with the LUT applied on the phone. The two HLG frames are HLG signals shown without HDR conversion, so they look dull here. Rec.2020 HLG and Rec.2100 HLG hold the same values, because Rec.2100 HLG is the HLG curve on Rec.2020 primaries.

### Conversions

Click a name to open the `.cube` file.

| **No LUT (Apple Log 2)**<br>![Apple Log 2 without a LUT](frames/AppleLog2_no_LUT.jpg) | [**Rec.709 gamma 2.4**](Apple%20Log%202/AppleLog2_to_Rec709_65.cube)<br>![Rec.709 gamma 2.4](frames/AppleLog2_to_Rec709_65.jpg) |
| :---: | :---: |
| [**Rec.2100 HLG**](Apple%20Log%202/AppleLog2_to_HLG_65.cube)<br>![Rec.2100 HLG](frames/AppleLog2_to_HLG_65.jpg) | [**Rec.2100 HLG (scene)**](Apple%20Log%202/AppleLog2_to_HLG_Scene_65.cube)<br>![Rec.2100 HLG (scene)](frames/AppleLog2_to_HLG_Scene_65.jpg) |
| [**Rec.2020 HLG**](Apple%20Log%202/AppleLog2_to_Rec2020_HLG_65.cube)<br>![Rec.2020 HLG](frames/AppleLog2_to_Rec2020_HLG_65.jpg) | |

### Camera looks

| [**ARRI Alexa**](Apple%20Log%202/Camera%20looks/AppleLog2_to_ARRI_Alexa_Rec709_65.cube)<br>![ARRI Alexa](frames/AppleLog2_to_ARRI_Alexa_Rec709_65.jpg) | [**Blackmagic Gen 5 Extended Video**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Blackmagic_Gen5_ExtendedVideo_65.cube)<br>![Blackmagic Gen 5 Extended Video](frames/AppleLog2_to_Blackmagic_Gen5_ExtendedVideo_65.jpg) | [**Blackmagic Pocket 4K Video**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Blackmagic_Pocket4K_Video_65.cube)<br>![Blackmagic Pocket 4K Video](frames/AppleLog2_to_Blackmagic_Pocket4K_Video_65.jpg) |
| :---: | :---: | :---: |
| [**DJI Zenmuse X7**](Apple%20Log%202/Camera%20looks/AppleLog2_to_DJI_X7_Rec709_65.cube)<br>![DJI Zenmuse X7](frames/AppleLog2_to_DJI_X7_Rec709_65.jpg) | [**Hasselblad (DJI Mavic 3)**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Hasselblad_Mavic3_Rec709_65.cube)<br>![Hasselblad (DJI Mavic 3)](frames/AppleLog2_to_Hasselblad_Mavic3_Rec709_65.jpg) | [**Hasselblad Vivid (DJI Mavic 3)**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Hasselblad_Mavic3_Vivid_Rec709_65.cube)<br>![Hasselblad Vivid (DJI Mavic 3)](frames/AppleLog2_to_Hasselblad_Mavic3_Vivid_Rec709_65.jpg) |
| [**Leica Cine**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Leica_Cine_Rec709_65.cube)<br>![Leica Cine](frames/AppleLog2_to_Leica_Cine_Rec709_65.jpg) | [**Leica Pure**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Leica_Pure_Rec709_65.cube)<br>![Leica Pure](frames/AppleLog2_to_Leica_Pure_Rec709_65.jpg) | [**Panasonic VariCam V-709**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Panasonic_VariCam_V709_65.cube)<br>![Panasonic VariCam V-709](frames/AppleLog2_to_Panasonic_VariCam_V709_65.jpg) |
| [**RED IPP2 low contrast**](Apple%20Log%202/Camera%20looks/AppleLog2_to_RED_IPP2_LowContrast_Rec709_65.cube)<br>![RED IPP2 low contrast](frames/AppleLog2_to_RED_IPP2_LowContrast_Rec709_65.jpg) | [**Sony Cine+709**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Sony_Cine709_65.cube)<br>![Sony Cine+709](frames/AppleLog2_to_Sony_Cine709_65.jpg) | [**Sony LC-709**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Sony_LC709_65.cube)<br>![Sony LC-709](frames/AppleLog2_to_Sony_LC709_65.jpg) |
| [**Sony LC-709 Type A**](Apple%20Log%202/Camera%20looks/AppleLog2_to_Sony_LC709_TypeA_65.cube)<br>![Sony LC-709 Type A](frames/AppleLog2_to_Sony_LC709_TypeA_65.jpg) |  |  |

### Cinematic looks

Ten looks graded in DaVinci Wide Gamut on a Resolve grade node, between the Apple Log input transform and the Rec.709 output transform. Each one exists for Apple Log and Apple Log 2.

| [**Deep Contrast**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Deep_Contrast_Rec709_65.cube)<br>Neutral colour with a strong contrast curve and rich blacks.<br>![Deep Contrast](frames/AppleLog2_to_Deep_Contrast_Rec709_65.jpg) | [**Teal Orange**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Teal_Orange_Rec709_65.cube)<br>Teal shadows and blues, warm skin and highlights.<br>![Teal Orange](frames/AppleLog2_to_Teal_Orange_Rec709_65.jpg) |
| :---: | :---: |
| [**Bleach Bypass**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Bleach_Bypass_Rec709_65.cube)<br>Half the saturation, hard contrast, silver highlights.<br>![Bleach Bypass](frames/AppleLog2_to_Bleach_Bypass_Rec709_65.jpg) | [**Golden Hour**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Golden_Hour_Rec709_65.cube)<br>Warm light, soft contrast, golden highlights.<br>![Golden Hour](frames/AppleLog2_to_Golden_Hour_Rec709_65.jpg) |
| [**Nordic Noir**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Nordic_Noir_Rec709_65.cube)<br>Cold, muted colour with deep contrast. Skin keeps some warmth.<br>![Nordic Noir](frames/AppleLog2_to_Nordic_Noir_Rec709_65.jpg) | [**Emerald Night**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Emerald_Night_Rec709_65.cube)<br>Green shadows, blues pulled to cyan, darker exposure.<br>![Emerald Night](frames/AppleLog2_to_Emerald_Night_Rec709_65.jpg) |
| [**Faded Film**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Faded_Film_Rec709_65.cube)<br>Lifted blacks, low contrast, soft warm highlights.<br>![Faded Film](frames/AppleLog2_to_Faded_Film_Rec709_65.jpg) | [**Moonlight**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Moonlight_Rec709_65.cube)<br>Day for night: one stop darker, blue and muted.<br>![Moonlight](frames/AppleLog2_to_Moonlight_Rec709_65.jpg) |
| [**Mono Noir**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Mono_Noir_Rec709_65.cube)<br>Black and white with deep contrast. A warm balance before the mix darkens blues.<br>![Mono Noir](frames/AppleLog2_to_Mono_Noir_Rec709_65.jpg) | [**Vivid Pop**](Apple%20Log%202/Cinematic%20looks/AppleLog2_to_Vivid_Pop_Rec709_65.cube)<br>Clean, bright and saturated for commercial work.<br>![Vivid Pop](frames/AppleLog2_to_Vivid_Pop_Rec709_65.jpg) |

### Film looks

Kodak 2383 and Fujifilm 3513DI print film looks at three white points, 64 points.

| [**Fujifilm 3513DI D55**](Apple%20Log%202/Film%20looks/Apple%20LOG%202%20to%20Fujifilm%203513DI%20D55%20Rec709%20G2-4.cube)<br>![Fujifilm 3513DI D55](frames/Apple_LOG_2_to_Fujifilm_3513DI_D55_Rec709_G2-4.jpg) | [**Fujifilm 3513DI D60**](Apple%20Log%202/Film%20looks/Apple%20LOG%202%20to%20Fujifilm%203513DI%20D60%20Rec709%20G2-4.cube)<br>![Fujifilm 3513DI D60](frames/Apple_LOG_2_to_Fujifilm_3513DI_D60_Rec709_G2-4.jpg) | [**Fujifilm 3513DI D65**](Apple%20Log%202/Film%20looks/Apple%20LOG%202%20to%20Fujifilm%203513DI%20D65%20Rec709%20G2-4.cube)<br>![Fujifilm 3513DI D65](frames/Apple_LOG_2_to_Fujifilm_3513DI_D65_Rec709_G2-4.jpg) |
| :---: | :---: | :---: |
| [**Kodak 2383 D55**](Apple%20Log%202/Film%20looks/Apple%20LOG%202%20to%20Kodak%202383%20D55%20Rec709%20G2-4.cube)<br>![Kodak 2383 D55](frames/Apple_LOG_2_to_Kodak_2383_D55_Rec709_G2-4.jpg) | [**Kodak 2383 D60**](Apple%20Log%202/Film%20looks/Apple%20LOG%202%20to%20Kodak%202383%20D60%20Rec709%20G2-4.cube)<br>![Kodak 2383 D60](frames/Apple_LOG_2_to_Kodak_2383_D60_Rec709_G2-4.jpg) | [**Kodak 2383 D65**](Apple%20Log%202/Film%20looks/Apple%20LOG%202%20to%20Kodak%202383%20D65%20Rec709%20G2-4.cube)<br>![Kodak 2383 D65](frames/Apple_LOG_2_to_Kodak_2383_D65_Rec709_G2-4.jpg) |

## Trademarks

ARRI, Sony, Panasonic, RED, Blackmagic Design, DJI, Hasselblad, Leica and Apple are trademarks of their owners. The names identify the look that each LUT matches.
