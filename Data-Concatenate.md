```
// todatasplit.py 

import os 

import shutil 

ori_image="../input/yoga6class/" new_image="../new_input/yoga6class/" balancing_file = os.path.dirname(new_image + "balancing/") print(balancing_file) if not os.path.exists(balancing_file): os.makedirs(balancing_file) # make file inverted_file = os.path.dirname(new_image + "inverted/") if not os.path.exists(inverted_file): os.makedirs(inverted_file) # make file reclining_file = os.path.dirname(new_image + "reclining/") if not os.path.exists(reclining_file): os.makedirs(reclining_file) # make file sitting_file = os.path.dirname(new_image + "sitting/") if not os.path.exists(sitting_file): os.makedirs(sitting_file) # make file standing_file = os.path.dirname(new_image + "standing/") if not os.path.exists(standing_file): os.makedirs(standing_file)
```