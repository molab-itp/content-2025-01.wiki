## week 1

*started learning [LinkedIn Learning_Swift](https://www.linkedin.com/learning/swift-5-essential-training)and 100days of Swift UI.

## week 2 
learning swift ui orz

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
-Display color information in hex and RGB formats -instructed by GPT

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

## Week 8
for this week I tried to create a video filter, using my previous p5 as reference. Still debugging...also having some problem on loading the real time video.

## Week 9
Started final project ideation.

I got some ideas, one is a boiling egg app:  a live visualization of how your egg "looks" inside during boiling and will receive visual alerts when it’s ready. Add elements like music, color shifts, and ambient sounds.

The second one is based on the traditional Chinese Five Elements system (Wood, Fire, Earth, Metal, Water), this app suggests a "lucky color" each day to wear for your outfit. I check the Chinese lunar calendar (黄历) almost every day and pick outfit colors based on the elements each day. This app brings that personal ritual more minimal and easy to use.

Those two are challenging, one incorporate lots of visual changes and sync the timer with the visual, one need calling a lunar calendar api or generate maybe sixty years using a Python script..?

## Week 10
Decided to continue doing the "lucky color" app, that suggests daily lucky colors for outfits based on the traditional Chinese Five Elements system. Did a little draft about the main page interface composition, will do a detailed one! 
<img width="488" alt="截屏2025-04-15 上午9 45 14" src="https://github.com/user-attachments/assets/b6854d99-1b5d-41e1-9878-6a8ad170b0f6" />

Working on developing the full lunar calendar database, used a lot of time exploring two resources on git( https://github.com/OPN48/cnlunar ) and ( https://github.com/zqzess/openApiData ） and learned what they are doing, also tried python but still debugging a lot at this time, while using Claude as a helper.

Will update more detailed progress record when have time.


Project timeline planning:

4.8-4.18 Project setup and basic learning, figure out the lunar calendar data behind it;Full ui design on Figma.

4.19-4.22 Write the calculation logic, make sure it can work on 4.22's class;

4.22-4.29 Finish the UI and Add simple animation effects, do a full test and fix the problem；

4.29-5.6 final testings and done!

## Week 11 Daily Progress 

4/15
found this platform, exploring it:https://6tail.cn/calendar/api.html

4/20
I've successfully implemented the core functionality to calculate daily lucky colors based on Chinese Five Elements theory. The app correctly follows the generative cycle (Wood→Fire→Earth→Metal→Water→Wood) to recommend colors.
Added a date picker allowing users to view lucky colors for any date.
Next week will focusing on UI design.

UI kit version：
<img width="488" alt="截屏2025-04-21 下午11 02 27" src="https://github.com/user-attachments/assets/13ea5a66-bdba-4d8f-9975-897a2a981cd6" />

Swift UI version：
<img width="488" alt="截屏2025-04-22 上午10 26 31" src="https://github.com/user-attachments/assets/c8884807-fd4f-4231-8d2a-0b3b938244f6" />

