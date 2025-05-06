# Final Project: Room Scan Annotate
***

Update 4 (5/5/2025): I got rid of some Camera Movement UI buttons and tried making the camera buttons more responsive to a change in angle. 

***

Update 3 (4/28/2025): I made more progress, especially in making notes more readable. I finally cracked how to add background color to 3D text. Moreover, I decided to make the walls of the model more transparent so that text didn't cut off through a wall. Also, I figured out how to change the color of the skybox around the model so it didn't have to always be a black void. Before the last week, I'd like to:

-— make camera moving ui prettier and more accurate

-— can I make the walls/objects different colors in 3D model? Use color picker for user to select color and transparency of each thing? - answer is yes, I found.

-— Have a changeable thumbnail in gallery view that the user can set

-- If I have time (probably won't), maybe I can add cubemaps/images to the skybox picker. 

***

Update 2 (4/22/2025): I made a little more progress. I figured out how to make the text bigger for each annotation and actually got the edit and delete buttons to work (they did not previously). I also made the room titles edit-able in the detail view and gallery view. I added some camera buttons to move the camera around, and it works most of the time.

I still want to beautify the UI and make the dot square like a sticky note, and Scenekit more intuitive.
***

Working off of [Create a 3D model of an interior room by guiding the user through an AR experience]
(https://developer.apple.com/documentation/roomplan/create_a_3d_model_of_an_interior_room_by_guiding_the_user_through_an_ar_experience),
I want to make an app where you create a 3D model of an interior room through an AR experience. Then, I want to annotate the model by placing a dot on the model in SceneKit and picking it from a gallery.

<img width="905" alt="Screenshot 2025-04-15 at 9 42 30 AM" src="https://github.com/user-attachments/assets/abb79106-5eb0-4818-b59f-9b48ab9c8dfb" />

***

Update: I made progress adding a dot in Scenekit after the model is created. I also created the gallery for each 3D model scan.

![IMG_3454](https://github.com/user-attachments/assets/aa8627ae-331a-4f1d-88ea-1f3f5fc59c1f)

It's not pretty currently, but it's good progress and validates that the basic functionality of what I'm going for is feasible. Next, I want to make the dot square like a sticky note, make the SceneKit view more user-friendly to rotate, bigger text in space, and a smoother process overall.

***


## what programming languages have you used? how much?

I am experienced in Javascript, Python, C, Java, SQL, HTML/CSS, and PHP. I love learning code!



## what is your favorite mobile app and why?

My favorite mobile app is Solitaire. I find it very relaxing while traveling and listening to music. I need to try Balatro.


## if you have a concept for a final project write a short description
I want to make a basketball game. A player can dribble, move around, and shoot. At first, I want to make a practice mode. Then, I want to play 1-on-1 versus an AI/CPU. Ultimately, a 3-on-3 game with passing and set plays would be the dream, but I don't think I'll get that far by the end of this course.

***
## 1/21/2025 – did first 2 days of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)
Nothing too groundbreaking here. Introduces variables (declared with var), constants (declared with let), printing, integers, strings, multi-line strings, string interpolation, booleans. Videos go over basic core concepts in most programming languages. It is really nice that Swift is a newer language that emphasizes convenience, particularly with string interpolation and certain built-in functions (toggle for booleans, multiple string functions). Covers a lot in a short amount of time.

***
## 1/23/2025 – did days 3 and 4 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)
Lots of good stuff with arrays, dictionaries, sets, and enums. I had encountered arrays, dictionaries, and sets before (took a lot longer to get to these data types in previous classes). Swift makes them very easy to use but also a bit confusing when declaring since they all use the same symbols of brackets and parentheses. But these are very powerful and Swift makes them easier than other strictly-typed languages.

Enums I had not encountered. I’ve heard of cases so was familiar with that concept.

***

## 1/24/2025 – did day 5 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

This section had a slight uptick in difficulty but nothing I have not seen before. I had to refresh myself on how the ternary operator worked. I also had to learn how Swift uses the “>” and “<” to compare strings (based on cumulative Unicode values, it turns out).

***

## 1/26/2025 – did day 6 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Loops! Very essential. Again, not much new for me here except for learning the range syntax for loops (1…100, 1..<100, 1…). This was very helpful and good to know. Also, it’s good to know you can name loops to keep track and break a loop properly when dealing with nested loops.

***

## 1/27/2025 – did day 7 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Finished out the week with good ol' functions. Took awhile to get used to naming parameters, calling parameters with names, and returning a single-line expression without the word 'return'

***

## 1/29/2025 – did day 8 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Covered throws, throw, try, catch, do. All are familiar concepts, though Swift presents new twists. The newness came from defining errors with enums and the format of the do-try-catch blocks. But it all made sense, and I find it more helpful than other languages with do-try-catch. I had **one question from this section: How can I present the actual error alongside the printed message I define?** 

Example below:

 `do {
   let result = try checkPassword(stringA)
     print("Password rating: \(result)")
  } 


***


catch PasswordError.short{
    print("Please use a longer password.") **//how to include actual error alongside on console??**
 } 
***


catch PasswordError.obvious{
    print("You serious bro?")
 } 
***

catch{
    print("Error!")
 }
***

 `
***

## 1/31/2025 – did day 9 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Learned a lot on this day. Closures are Swift's version of callback functions. Having that reference point, I was able to understand the concept, though the parameters having names confused me some. Eventually, I got the hang of syntax and saw how convenient closures can eventually be. In particular, the shorthand syntax is helpful for the built-in functions such as sorted, filter, etc. The code all took me a while to debug and process mentally, but everything made sense. 

***

## 2/2/2025 – did day 10 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Learned a lot on this day about structs. Structs remind me a lot of classes and objects from Java and other languages. Swift has made properties, methods, getting/setting, initializing more intuitive than past languages (believe it or not). Property Observers were a new thing for me, and they are very handy in processing monotonous and repetitive simple actions in code (which will be a lot in any program). However, I am confused about **the WillSet property observer** and would like a more comprehensive demonstration on that. 

***

## 2/6/2025 – did day 11 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Learned about access control and static. A good review as this is handled much differently than in Java, and I had forgotten how these concepts worked. Access control is essential when running a program handing actual data, making sure sensitive informations stays private. The static property is helpful for accessing values and methods across an application without having to navigate instantiation of different structs. 

***

## 2/7/2025 – did day 12 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Learned about classes and how they're different from structs in Swift. Classes have key differences:

* Classes do not come with synthesized memberwise initializers.
* One class can be built upon (“inherit from”) another class, gaining its properties and methods.
* Copies of structs are always unique, whereas copies of classes actually point to the same shared data.
* Classes have deinitializers, which are methods that are called when an instance of the class is destroyed, but structs do not.
* Variable properties in constant classes can be modified freely, but variable properties in constant structs cannot.

I was familiar with inheritance, initialization, and overriding. Deinitializing was a new concept but a very straightforward one that's helpful for tracking. The idea of a class being a reference type was also new to me, but I understood quickly how copying between classes changed the underlying pot of data they shared. A lot of learning Swift is learning what's good for memory (classes refer to spots in memory, can change) vs. what is not ideal (structs needing to be unique and each take up a chunk of memory). 

***

## 2/19/2025 – did day 13 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Learned about protocols and extensions. Reminded me a lot of interfaces and implementations from Java and OOPs. Key difference is that they work together in a more clear and powerful cross-application way.

***

## 2/21/2025 – did day 14 of [100 days of SwiftUI](https://www.hackingwithswift.com/100/swiftui)

Learned about optionals and nil coalescing. I'll need to learn more about these but I somewhat understand how they're used to prevent apps crashing in case data does not cooperate (which it often does in real applications).
***
## 2/28/2025 - 3/2/2025 - did Week 05 Homework 
Made a basketball scoreboard and 3D spinning basketball with SceneKit. Code is very messy and needs refactoring but I achieved a scoring system using App Storage. 
***

## 3/5/2025 - 3/11/2025 - did Week 06 Homework 
Cleaned up my basketball scoreboard by refactoring code and implemented JSON to save data and sessions. Tweaked the 3D basketball marginally so that it could be seen on first view and have actual rotation interaction.

***

## 3/12/2025 - 3/18/2025 - did Week 07 Homework - Photo Graffiti

Goal: Make an app where a user can upload photos and then draw over the photos

-------------------------------------------------------------------------------

Approach #1: Canvas + ColorPicker + PhotoPicker (NO AI)

I started with importing code from [Drawing Together](https://developer.apple.com/documentation/groupactivities/drawing_content_in_a_group_session) and Instafilter (John Henry Thompson/Hacking with iOS) 

The result is present in ContentView.swift. I wasn't quite satisfied as you have to start drawing below the image in order to draw over it. Also, anytime you change the line's color, it changes every line you've drawn before. 

I saw this [article](https://levelup.gitconnected.com/swiftui-color-picker-2-ways-f825230f1569) mention a UIColorPickerViewController method of changing colors. This led me to change approach. 

-------------------------------------------------------------------------------

Approach #2: UIColorPickerViewController + UIViewControllerRepresentable, assisted by [Claude.AI](https://claude.ai/chat/4d621eea-b6c9-453a-8867-69760dd346c4)

For the sake of time, I described my troubles to claude.ai and received the UIViewControllerRepresentable and a class structure setup for DrawingView and calling functions for each UI Element - buttons, slider, image, etc

This took some time to tweak but proved to be more powerful and closer to the vision for my app. Unfortunately, it uses UIKit so I need to update in the future to more friendly SwiftUI.

-------------------------------------------------------------------------------

Further Additions in the future: adding stickers/other images into image, another color picker for the background, sending/sharing creations


***

## 3/19/2025 - 3/31/2025 - Spring Break + did Week 08 Homework

[08-handDetectDraw](https://github.com/ryrotella/molab-2025-01-rotel/tree/main/08-handDetectDraw)

An app that uses Vision to map out hand poses. Users can change color and line width of drawings over a hand. I started by finding this code for inspiration. 

[WWDC2020 - Detecting Hand Poses with Vision](https://developer.apple.com/documentation/vision/detecting-hand-poses-with-vision)

Example for that--using UI Kit unfortunately--I discovered but chose not to incorporate with given time constraints.

I found some good resources to set up Vision and Hand Pose in Swift, seen in project README. 

In the future, I would like to add the ability to draw in real time with the captured Hand Pose. For now, I settled for adjusting the lines drawn on hands with a line width adjuster and color picker to see colors change on hands.


***

## 4/1/2025 - Final Project Ideas

I really want to make a basketball game for my final project. I have not found one that provides a satisfying simulation of dribbling and shooting as one person. In particular, I am curious if the seisometer can work in capturing dribble physics. I know this is ambitious and only want to build a prototype which I can build further going forward.

I need a backup idea in case this gets to be too much for this semester. I have been doing a lot of code around drawing, but I do not think I will keep following that path, as that's been pretty well covered by other developers. 

***
## 4/1 - 4/8 - Week 9 HW 

[Youtube Gallery](https://github.com/ryrotella/molab-2025-01-rotel/tree/main/Week09-YoutubeGallery)

***
## 4/8/2025 - Final Project Idea 2

I want to make a house design/staging app using [RoomPlan](https://developer.apple.com/documentation/roomplan/providing-custom-models-for-captured-rooms-and-structure-exports) - want to display floorplans and view each in 3D - scan a room and be able to redecorate - good for house and scene design - be able to see 3d models with clients - notate with sticky notes with a to-scale model - create a scan of model that you can edit/annotate/decorate - each scan as its own item - menu format like Netflix - contact data, save buyers to a specific floorpan




 