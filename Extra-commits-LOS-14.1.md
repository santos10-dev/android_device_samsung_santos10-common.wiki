********Commits needed to have a working ROM********

-- external/libavc  
a5c48c4 libavc: do not enforce sse4.2 for clovertrail  

-- external/libhevc  
ab370c1 libhevc: do not enforce sse4.2 for clovertrail  

-- frameworks/base  
6986871c413 inputservice: Allow disabling the usage of cursor layers.  

-- frameworks/native  
9572bf990 Enable loading multiDisplay Service  
e84256129 sensorservice: update to N  
c16382f16 sensorservice: Add legacy sensors fusion.  

-- hardware/intel/common/omx-components  
e2dee7e Revert "Workaround: don't align video output frame height with 32 lines."  

-- hardware/intel/img/psb_headers  
8ca02ac intel: libmediaparser: cleanup vbp_loader.h  
1fce14a intel: libmediaparser: Add support for mixvbp KK blobs  

********Extra commits from my ROM********

-- frameworks/base  
2c93138820f keyguard: rotate lock screen when orientation is locked  
a1cee9bdb68 Secure and cleanup signature spoofing permission  
1ef4110e20f Add signature Spoofing permission