## week 1

*started learning [LinkedIn Learning_Swift](https://www.linkedin.com/learning/swift-5-essential-training)and 100days of Swift UI.

## week 2 

## week 3 Swift UI
Learning:
10 PRINT：choose from / and \.

I entered the 10th day of 100days of Swift UI, 10/14 goal. I feel I can learn faster through doing project than following tutorials, so I'll finish the last five days while creating projects.

Week 3 Homework: 
I want to use 10print as a grass field, and put some birds on it.I added eyes to them, and I want they looed at where user's finger touched.

I use chat gpt to help me debug, for example:
1. I attached the touch gesture only to the area where the birds were drawn. This meant that when user clicked or touched outside that area, the finger position wasn't updated. As a result, the birds' eyes always looked at the default (top-left) position. I then asked GPT and added a transparent, full-screen layer that captures touch gestures over the entire screen. Now, no matter where you click, the finger position updates correctly, and the birds' eyes follow your finger.

Notes: 
UIKit, UIScreen，GeometryReader
Write references and intros in README
break out into several Views to manage bigger projects


About final ideas...🤔

## Week 4 SWIFT UI & Audio
<img width="200" alt="截屏2025-03-01 下午10 50 05" src="https://github.com/user-attachments/assets/0200ca7e-3173-4157-9cbf-254b8c6375d7" />
finished linkedin learning

## Week 5
## Week 7
I create an app allows users to extract dominant colors from selected images and displays them as color swatches
<img width="407" alt="截屏2025-03-18 上午12 22 25" src="https://github.com/user-attachments/assets/872b445c-5279-4aa1-839f-2163130323c9" />

Features:
-Select images from your photo library
-Extract 5 dominant colors from any image
-Display color information in hex and RGB formats
-Clean, intuitive UI with fullscreen support

User Interface (SwiftUI):

Built using SwiftUI for modern, declarative UI development
Implemented GeometryReader for responsive layouts
Used ZStack and ignoresSafeArea for proper fullscreen display
Created custom color swatch components for clear information presentation

Image Processing:

Implemented pixel-level image analysis using CoreGraphics
Developed color quantization algorithm to group similar color shades
Used frequency analysis to identify dominant colors
Processed images asynchronously on background threads for smooth UI experience