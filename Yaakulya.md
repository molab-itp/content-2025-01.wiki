### Week 05 Homework Link

Project Link : [Week 5 Assignment](https://github.com/yaakulya123/molab-2025-01-Yaakulya/blob/main/Week5/Week5_Storage/Week5_Storage/ContentView.swift) 

- At first, persistent user data (username, profile color, avatar) wasn’t synchronizing correctly across views, resulting in inconsistent displays upon login. Resolved this by using individual `@AppStorage("key")` declarations in each view and leveraging SwiftUI bindings so that updates in one view immediately propagated to all dependent views.

- Experienced abrupt and unsmooth UI transitions when toggling login/logout states due to insufficient animation configuration. Overcame this by wrapping state changes within `withAnimation { ... }` blocks and applying `.transition()` and `.animation()` modifiers on key UI elements, which yielded a cohesive and fluid user experience.



### Week 04 Homework Link

Project Link : [World Clock Music](https://github.com/yaakulya123/molab-2025-01-Yaakulya/tree/main/Week4/Week4_AudioHW/Week4_AudioHW)

- Initially, only the local time was updating dynamically, while world clocks were static. Used `@State private var currentTime = Date()` and a `Timer` to update all clocks. Each city’s time zone was applied dynamically using `TimeZone(identifier:)` to ensure accurate updates.

- Faced a Swift type mismatch error (`Bool` vs `Void`) when trying to toggle play/pause using the ternary operator. Rewrote `togglePlayback()` function using an explicit `if-else` statement instead of `isPlaying ? player.play() : player.pause()`, ensuring smooth audio control without type conflicts. 


### Week 03 Homework Links 

Project Link: [Click Here](https://github.com/yaakulya123/molab-2025-01-Yaakulya/tree/main/Week3/SlashDesign_Week3/SlashDesign_Week3)

- I spent most of my time learning how the `Canvas` view works and how to draw random diagonal lines using `Path`. At first, I tried using `Rectangle()` instead of `Path`, but it didn’t work because `Rectangle()` doesn’t allow drawing diagonal lines. I fixed this by using `Path.move(to:)` and `Path.addLine(to:)` to create slashes.

- Initially, the pattern kept clearing and restarting, which wasn’t what I wanted. I struggled to find a way to stop drawing once the grid was full. After testing different conditions, I fixed it by adding a `currentIndex` variable that tracks the number of drawn elements. When it reaches the grid limit, I stop adding new lines.

### Week 02 Homework: 

Project Link:  [Animals + BatMan Logo](https://github.com/yaakulya123/molab-2025-01-Yaakulya/blob/main/Week2/MyPlayground.playground/Contents.swift)

- Initially ASCII files were not loading as expected, but I fixed by ensuring that all `.txt` files were placed inside the `Resources` folder in the Playground package.
- There was an Syntax error in `print("Failed to load ASCII image: \(filename)\" )` , took a lot of time to figure out the logic but realized that syntax is incorrect so I fixed incorrect escape sequence by removing unnecessary backslashes.
- Helpful Resource:[ASCII Art Batman Collection](https://www.asciiart.eu/comics/batman) – This page was very useful for ASCII archives, I've taken batman ASCII image from here!

### Week 01 Homework Links
- Name: Yaakulya [Week 1 Homework: Swift Basics – Variables, Loops, and Functions](https://github.com/yaakulya123/molab-2025-01-Yaakulya)
- [Week 1 Playground Code](https://github.com/yaakulya123/molab-2025-01-Yaakulya/blob/main/Week1/Week01.playground/Contents.swift)

Today, I worked on setting up my environment which included creating a GitHub repository, using GitHub Desktop to clone and manage repos and uploading my files to the repository. I also learned how to edit the class wiki in Markdown to share my work, which was new and easy to commit any changes if needed.

In Swift, I completed Day 1 tutorial: Variables, constants, strings, and numbers. I particularly focused on understanding the basics of variables, loops, and functions by writing a program to create an emoji wave pattern. Each row starts with increasing spaces and cycles through emojis using the modulo operator (%). I used `String(repeating:)` to dynamically align the emojis, and while formatting the output and understanding the logic of cycling emojis were initially tricky, breaking the task into smaller parts helped. Setting up the Xcode Playground and working with GitHub for version control were valuable experiences, though I initially struggled with result visibility which I resolved by activating the console using `Command + Shift + Y`. 

Overall, it was a good start to practicing programming basics and getting familiar with the workflow.
Time spent: 4 Hours 

------

### What programming languages have you used? How much?
- Python: I have experience with **Python** at an intermediate level. I have used it extensively for data analysis, scripting, and building small projects. I’m also familiar with libraries like NumPy and Pandas. 
- C: I have a beginner to intermediate understanding of **C**, mainly from academic assignments. I’ve used it to learn data structures, algorithms, and low-level programming concepts which helped me build a solid foundation in programming.
- JavaScript: With **JavaScript**, I have beginner-level experience. I’ve worked on basic web development tasks, such as manipulating the DOM and creating small interactive features with P5.js.


### What is your favorite mobile app and why?
- My favorite app is Apple Music because it provides personalized recommendations, seamless integration with my Apple devices, curated playlists, and high-quality audio. It always enhances my listening experience and sets the perfect mood! 

### If you have a concept for a final project write a short description
- I'm not sure if this will be my final idea, but I’d love to create an app for solo and budget travelers. The app would help users find cheap flight deals, offer smart packing suggestions based on trip length, weather, and planned activities, provide real-time safety alerts about areas to avoid, and connect solo travelers nearby with similar interests, like hiking, exploring or photography.

----
### Day 25: Building a Multi-Screen App with Navigation  

Today, I worked on building a **multi-screen app** using SwiftUI’s navigation tools. I created a simple app with a list of items that users could tap to view details on a new screen. I used `NavigationView` and `NavigationLink` to set up the navigation, and it felt intuitive to move between screens. I also added a custom back button to the detail view using the `navigationBarItems()` modifier, which gave me more control over the navigation bar. One thing I liked was how easy it was to pass data between views—I simply passed a `Binding` or `@State` variable to the detail view, and it updated seamlessly.  To make the app more interactive, I added a button on the detail screen that updated the item’s data, and the changes were reflected on the main list screen. By the end of the day, I had a mini fully functional multi-screen app, and it reminded me how powerful SwiftUI’s navigation system is for building complex UIs. I’m excited to use these skills in bigger projects!  


### Day 24: Exploring Core Data in SwiftUI  

Today, I took more time understanding into **Core Data**, Apple’s framework for managing persistent data. I started by setting up a Core Data model in Xcode, creating entities like `Task` with attributes such as `title` and `isCompleted`. Then, I integrated Core Data into a SwiftUI app using the `@Environment(\.managedObjectContext)` property wrapper.  I built a simple to-do list app where users could add, delete, and mark tasks as completed. Fetching data was straightforward with the `@FetchRequest` property wrapper, which automatically updated the UI when the data changed. I also learned how to save and delete data using the managed object context, and it felt empowering to see the app persist data even after closing and reopening it. One challenge was understanding how Core Data works under the hood, but the hands-on practice helped clarify things. 


### Day 23: Building a Simple Game with SwiftUI  

Today, I decided to have some fun and build a **simple game** using SwiftUI! Following the [Day 23 material](https://www.hackingwithswift.com/100/swiftui/23), I created a "Tap the Shape" game where the goal is to tap a moving shape as many times as possible within a time limit. I started by setting up a `@State` variable to track the score and another for the timer.  The shape—a circle—moved around the screen using random coordinates, and I used a `TapGesture` to detect when the user tapped it. Each tap increased the score, and the circle jumped to a new position. To add pressure, I added a countdown timer that decreased every second, and when it hit zero, the game ended. I also added some basic animations to make the circle’s movement smoother and more dynamic. It was rewarding to see everything come together—the score updating, the timer ticking down, and the circle bouncing around. By the end of the day, I had a fully functional mini-game, and it reminded me how versatile SwiftUI is for building all kinds of apps, even games!  


### Day 22: Working with Gestures and Drags  

Today, I explored **gestures** in more depth, focusing on **drag gestures** and how to make views interactive. I started by creating a draggable circle that moves around the screen based on the user’s finger. Using the `DragGesture` modifier, I tracked the circle’s position and updated its offset in real-time. It was satisfying to see how responsive and smooth it felt!  Next, I tried combining gestures with animations. I built a card that snaps back to its original position when released, using a combination of `DragGesture` and `withAnimation`. This made the interaction feel more polished and intentional. I also experimented with gesture states, like detecting when a drag starts, changes, or ends, which opened up possibilities for more complex interactions.  One thing I realized is how gestures can make an app feel more intuitive and engaging. By the end of the day, I felt comfortable using gestures to create interactive and dynamic UIs. 

### Day 21: Exploring Animations and Transitions  

Today was all about making things move! I dove into **animations** and **transitions**. I started with simple animations, like making a button grow and change color when tapped. Using the `.animation()` modifier, I added smooth transitions to state changes, like toggling a switch or showing and hiding a view. Next, I explored **transitions**, which control how views appear and disappear. I created a view that fades in and out using the `.transition(.opacity)` modifier, and another that slides in from the edge of the screen with `.transition(.slide)`. It was fun to mix and match transitions with animations to create more complex effects.   One highlight was creating a custom transition using `AnyTransition` and `GeometryEffect`. I built a card flip animation that rotated a view 180 degrees, revealing another view on the back. It felt like building a mini magic trick! By the end of the day, I realized how much animations and transitions can elevate an app’s user experience, making it feel polished and professional.


### Day 20: Building Custom UI Components  

Today, I learn about **building custom UI components** in SwiftUI. I started by creating a reusable `CardView` component that wraps content in a styled container with padding, a background color, and rounded corners. This made it easy to reuse the same design across multiple parts of the app. I also experimented with creating a custom progress bar using `GeometryReader` to dynamically adjust its width based on a progress value.  Next, I built a `CustomButton` component that accepts a title and an action, and applies consistent styling like padding, background color, and corner radius. This was a game-changer for maintaining a consistent look and feel throughout the app. I also explored creating a `BadgeView` that displays a number inside a circle, which could be used for notifications or counts. One thing I loved was how SwiftUI’s composability makes it easy to combine these custom components into more complex UIs. For example, I used the `CardView` and `CustomButton` together to create a settings screen with a clean, polished design.  I’m excited to keep refining these skills!  


### Day 19: Working with Codable and JSON  

Today, I focused on **Codable** and how to work with **JSON**. Codable is a protocol that makes it easy to encode and decode data, and I used it to parse JSON data into Swift structs. I started by creating a simple `User` struct that conforms to `Codable`, with properties like `name`, `email`, and `age`. Then, I wrote a function to decode JSON data into an instance of the `User` struct. It felt like magic when the JSON string turned into a fully-fledged Swift object!  Next, I tried encoding data back into JSON. I created a `User` instance, converted it to JSON using `JSONEncoder`, and printed the result. This was super useful for understanding how data can be sent to or received from a server. I also experimented with nested JSON structures and learned how to handle optional values and custom coding keys.  

One challenge was dealing with errors during decoding, like missing keys or invalid data types. I used `do-try-catch` to handle these gracefully and provide meaningful error messages. By the end of the day, I felt confident working with `Codable` and JSON, which are essential for building apps that interact with APIs or save structured data. 

### Day 18: Exploring @StateObject and Data Persistence  

Today, I explored **@StateObject** and how it differs from `@ObservedObject` and I learned that `@StateObject` is used to create and manage an observable object within a view, ensuring it stays alive for as long as the view exists. This is perfect for managing data that belongs to a specific view. I created a simple `Counter` class with a `@Published` property for the count, and used `@StateObject` to initialize it in my view. Every time I tapped a button to increment the count, the UI updated automatically. Next, I focused into **data persistence** using `UserDefaults`. I built a small app that saves a user’s name to `UserDefaults` and retrieves it when the app relaunches. It was satisfying to see the data persist even after closing and reopening the app! I also learned about the limitations of `UserDefaults`—it’s great for small amounts of data, but for larger datasets, something like Core Data might be better.   

### Day 17: Understanding @ObservedObject and @Published  

Today, I dug into **@ObservedObject** and **@Published**, two key tools for managing data in SwiftUI. I learned how to use `@ObservedObject` to connect a view to an external class that holds data. I created a simple `User` class with a `@Published` property for the name, and when the name changed, the UI automatically updated. It felt like magic! I also tried binding the `@Published` property to a `TextField`, so typing in the field updated the class property directly. One thing that clicked was how `@ObservedObject` helps keep views clean by moving data logic outside of them. By the end of the day, I felt more confident managing data in SwiftUI, and I’m excited to use these tools in bigger projects.  


### Day 16: Working with TabView  

Today, I learned about **TabView** in SwiftUI, which lets us create tab-based navigation in an app. As explained in the [Day 16 material](https://www.hackingwithswift.com/100/swiftui/16), I built a simple app with three tabs: Home, Explore, and Settings. Each tab had its own view, and switching between them felt smooth and intuitive. I customized the tab icons using SF Symbols and added labels to make the navigation clear. One thing I liked was how easy it was to set up—just wrap your views in a `TabView` and add the `.tabItem()` modifier. I also tried using a `PageTabViewStyle` to create a swipeable onboarding screen, which worked surprisingly well. By the end of the day, I felt comfortable using `TabView` to organize my app’s navigation, and I’m excited to use it in more projects.  


### Day 15: Diving into Sheets and FullScreenCovers  

Day 15 was  about **presenting new views**—like opening a new window in a app. I explored two ways to do this: **sheets** and **fullScreenCovers**. Sheets are like pop-up views that slide up from the bottom, perfect for quick tasks or forms. I created a button that opens a sheet with a simple form inside—super handy for things like login screens. Then, I tried `fullScreenCover`, which takes over the entire screen, ideal for immersive experiences like onboarding or settings. I loved how easy it was to dismiss these views using the `presentationMode` environment variable. It felt like magic! By the end of the day, I realized how much smoother and more professional these transitions make an app feel. Can’t wait to use them in my next project!  


### Day 14: Exploring Alerts and Action Sheets  

Today I learnt about **alerts** and **action sheets**—those little pop-ups that grab our attention! Following the [Day 14 material](https://www.hackingwithswift.com/100/swiftui/14), I learned how to show alerts and action sheets in response to user actions. Alerts are perfect for important messages, like confirming a delete action, while action sheets are great for presenting multiple options, like choosing a photo source. I created a simple app where tapping a button triggers an alert with "OK" and "Cancel" buttons, and another button shows an action sheet with options like "Take Photo" or "Choose from Library." It felt empowering to see how easy it is to add these interactive elements. I also realized how important they are for guiding users and preventing mistakes. By the end of the day, I felt more confident in handling user interactions thoughtfully, and I’m excited to use these tools in my future projects!  


### Day 13: Working with Gestures in SwiftUI  

Today was all about **gestures**—making apps interactive and responsive to user input! As covered in the [Day 13 material](https://www.hackingwithswift.com/100/swiftui/13), I learned how to detect and respond to gestures like taps, drags, and long presses. Using the `onTapGesture`, `onLongPressGesture`, and `gesture()` modifiers, I created interactive views. I also built a draggable card using the `DragGesture` modifier, which updates its position as the user drags it across the screen. I also combined gestures with animations to create a smooth, snapping effect when the card is released. One fun experiment was creating a custom slider using `DragGesture`, where the thumb moves along a track based on the user’s finger position. By the end of today, I felt confident adding gesture-based interactions to my apps, making them feel more intuitive and engaging for users.  


### Day 12: More about Animations 

Day 12 was all about bringing UIs to life with **animations**! Following the [Day 12 material](https://www.hackingwithswift.com/100/swiftui/12), I learned how to create smooth, declarative animations in SwiftUI. Using the `.animation()` modifier, I animated changes to view properties like opacity, position, and size. For example, I created a button that grows and changes color when tapped, all with just a few lines of code. I also explored implicit vs. explicit animations—implicit animations automatically animate state changes, while explicit animations (using `withAnimation`) give you more control over when and how animations occur. One highlight was creating a loading spinner using `rotationEffect` and `animation`, which made the UI feel more dynamic and polished. Today, I was amazed at how easy it is to add professional-looking animations to SwiftUI apps, and I’m excited to experiment with more complex animations in the future.  


### Day 11: Understanding ScrollView and GeometryReader  

Today was all about mastering **ScrollView** and **GeometryReader**, two powerful tools in SwiftUI for handling scrolling content and custom layouts. Initially, I started with `ScrollView`, which allows users to scroll through content that doesn’t fit on the screen. I created a vertical `ScrollView` with a `VStack` inside to display a long list of items, and a horizontal `ScrollView` with an `HStack` for a carousel-like effect. Next, I explored `GeometryReader`, which provides access to the size and position of a view’s container. This was particularly useful for creating custom layouts, like a progress bar that dynamically adjusts its width based on available space. One challenge was understanding how `GeometryReader` interacts with its parent view, but experimenting with examples helped clarify its behavior. By the end of Day 11, I had a solid grasp of how to use `ScrollView` and `GeometryReader` to build dynamic, scrollable, and responsive UIs.  


### Day 10: Building Complex Layouts with Grids  

On Day 10, I dove into creating **complex layouts** using **grids** in SwiftUI. Grids are incredibly powerful for organizing content in rows and columns, and I learned how to use the `LazyVGrid` and `LazyHGrid` views to build flexible and efficient layouts. For example, I created a photo gallery using `LazyVGrid` with adaptive column sizes, ensuring the layout looks great on different screen sizes. I also experimented with fixed and flexible grid items, which allowed me to control the spacing and alignment of content precisely. One key takeaway was how `LazyVGrid` and `LazyHGrid` only render visible items, making them highly performant for large datasets. By the end of Day 10, I felt confident using grids to design complex, responsive layouts, and I’m excited to apply this knowledge to real-world projects.  


### Day 9: Working with Lists and Dynamic Data  

Today, I explored how to work with **lists** and **dynamic data**. Lists are a fundamental component for displaying collections of data, and I learned how to create them using the `List` view. For example, I built a list that displays an array of strings, with each item rendered as a `Text` view. I also learned how to make lists dynamic by using the `ForEach` view, which allows you to iterate over a collection and create views for each item. Additionally, I discovered how to add swipe-to-delete functionality to lists using the `.onDelete()` modifier. By the end of Day 9, I had a solid understanding of how to create and manage lists! 


### Day 8: Creating Custom Views and Modifiers  

I just learned how to create **custom views** and **custom modifiers**. Custom views allow you to break down complex UIs into smaller, reusable components. For example, I created a `CustomButton` view that encapsulates a button’s style and behavior, making it easy to reuse throughout the app. I also explored **custom modifiers**, which let you bundle multiple modifiers into a single, reusable method. For instance, I created a `TitleStyle` modifier that applies a specific font, color, and padding to a `Text` view. This not only reduces code duplication but also makes the UI more consistent. By the end of Day 8, I had a solid grasp of how to create and use custom views and modifiers, which are essential for building scalable and maintainable SwiftUI apps.  



### Day 7: Working with State and Binding  

Today, I focused on **state management** in SwiftUI, specifically the `@State` and `@Binding` property wrappers, as covered in the [Day 7 material](https://www.hackingwithswift.com/100/swiftui/7). The `@State` property wrapper is used to declare mutable state within a view, allowing SwiftUI to automatically update the UI when the state changes. For example, I created a `Toggle` that updates a `@State` variable called `isOn`, and the UI dynamically reflected the toggle’s state. I also learned about `@Binding`, which allows you to share state between views. For instance, I created a child view that accepted a `@Binding` property, enabling it to modify a `@State` variable from its parent view. This is particularly useful for creating reusable components that need to interact with external state. By the end of Day 7, I had a clear understanding of how `@State` and `@Binding` work together to manage data flow in SwiftUI, making it easier to build dynamic and interactive UIs.  

### Day 6: Working with Forms and Navigation  

Today, I explored **forms** and **navigation** in SwiftUI. Forms are a powerful way to group input controls like text fields, toggles, and sliders into a single, cohesive interface. I created a settings form using the `Form` view, which included a `TextField` for user input, a `Toggle` for enabling notifications, and a `Picker` for selecting themes. This automatically styled the controls in a clean, list-like structure. I also learned about **navigation**, which allows users to move between screens in an app. Using `NavigationView` and `NavigationLink`, I built a list of items where each item linked to a detail view. For example, tapping "Item 1" navigated to a detail view displaying "Detail for Item 1". I customized the navigation bar with modifiers like `.navigationTitle()` and `.navigationBarItems()` to improve the user experience. By the end of Day 6, I had a solid understanding of how to build interactive forms and implement navigation in SwiftUI, which are essential for creating user-friendly apps.  


### Day 5: Conditional Views and View Composition  

Just now I explored **conditional views** and **view composition** in SwiftUI. Conditional views allow you to show or hide views based on certain conditions, making your UI dynamic and responsive. For example, using an `if` statement inside a `ViewBuilder` (like a `VStack` or `Button`) lets you conditionally include or exclude views. In one example, I created a `VStack` that displays a welcome message if the user is logged in (`isLoggedIn` is `true`) or a login button if they aren’t. This approach is incredibly useful for creating adaptive interfaces that respond to changes in state or user input.  

I also learned about **view composition**, which is the practice of breaking down complex UIs into smaller, reusable components. Instead of writing a large block of code for a custom button, I created a reusable `CustomButton` view that accepts a `text` string and an `action` closure. This `CustomButton` can now be reused throughout the app, making the code cleaner and more maintainable. Another key concept was the use of the `@ViewBuilder` attribute, which allows you to create custom containers that accept multiple child views. For instance, I built a `Card` view that wraps its content in a styled container with padding, a white background, rounded corners, and a shadow. This `Card` view can be used to wrap any content, such as text or buttons, making it a versatile and reusable component. Now , I had a better understanding of how to create dynamic, reusable, and maintainable UIs using conditional views and view composition. .  



### Day 4: Understanding Views and Modifiers  

Today, I focused on deepening my understanding of **views** and **modifiers** in SwiftUI, as outlined in the [Day 4 material](https://www.hackingwithswift.com/100/swiftui/4). Views are the building blocks of SwiftUI, and everything you see on the screen—text, buttons, images—is a view. I learned that views can be combined and nested to create complex layouts. For example, a `Text` view inside a `Button` view creates a clickable text element.  

Modifiers are used to customize views. They are methods that you chain onto views to change their appearance or behavior. For instance, adding `.font(.title)` to a `Text` view changes its font size to the title style, and `.foregroundColor(.blue)` changes the text color to blue. I also explored how modifiers like `.padding()` and `.background()` can be used to add spacing and background colors to views. For example:  

`Text("Hello, SwiftUI!")
    .font(.largeTitle)
    .foregroundColor(.white)
    .padding()
    .background(Color.blue)
    .cornerRadius(10) `

### Day 3: Working with Images and Modifiers  

Today, I explored how to work with images in SwiftUI and learned about the power of modifiers to customize views. I started by adding an image to the UI using the `Image` view. For example, `Image("example-image")` loads an image named "example-image" from the asset catalog. I also learned about system icons using `Image(systemName:)`, which allows you to use SF Symbols—Apple’s built-in icon library. For instance, `Image(systemName: "star.fill")` displays a filled star icon.  

Modifiers were a major focus today. These are methods that you chain onto views to change their appearance or behavior. For example, adding `.resizable()` to an `Image` view makes it scale to fit its container, and `.frame(width: 100, height: 100)` sets its size. I also experimented with modifiers like `.cornerRadius(10)` to round the corners of an image and `.shadow(radius: 5)` to add a drop shadow. Another useful modifier was `.clipShape()`, which allows you to clip an image into shapes like circles or rectangles. For example, `.clipShape(Circle())` turns an image into a circular avatar.  

I also learned about the `overlay()` and `background()` modifiers, which let you layer additional views on top of or behind a view. For instance, adding a `Text` overlay to an image creates a caption effect. By the end, I felt comfortable using images and modifiers to create visually appealing and dynamic UIs. These tools are incredibly versatile, and I’m excited to see how they can be combined with other SwiftUI features to build even more complex designs.  




### Day 2: Building Layouts with Stacks  

Today, I delved deeper into SwiftUI’s layout system, focusing on stacks—`VStack`, `HStack`, and `ZStack`. These are essential for arranging views in vertical, horizontal, and layered layouts, respectively. I started with `VStack`, which arranges views vertically. For example, placing two `Text` views inside a `VStack` stacks them one above the other. Similarly, `HStack` arranges views horizontally, which is perfect for creating rows of elements like buttons or images. I also experimented with `ZStack`, which layers views on top of each other, useful for creating overlays or complex designs.  

One of the key concepts I learned was the `Spacer` view, which pushes content apart within a stack. For instance, using `Spacer()` in a `VStack` pushes views to the top and bottom, creating flexible layouts. I also explored alignment and spacing properties in stacks, such as `alignment: .leading` or `spacing: 20`, which give fine-grained control over how views are positioned. Additionally, I discovered the `padding()` modifier, which adds space around views to improve readability and aesthetics. For example, adding `.padding()` to a `Text` view ensures it doesn’t touch the edges of the screen.  

By the end of Day 2, I felt confident building basic layouts using stacks and modifiers. The combination of `VStack`, `HStack`, and `ZStack` provides a powerful toolkit for structuring UIs, and I’m excited to see how these concepts scale as I build more complex interfaces in the coming days.  

### Day 1: Introduction to SwiftUI  

Today, I started my journey into SwiftUI, Apple's declarative framework for building user interfaces. The biggest takeaway was understanding how SwiftUI simplifies UI development compared to UIKit by using a declarative syntax. Instead of writing lengthy, imperative code to describe how the UI should behave, SwiftUI allows you to declare what you want the UI to do. For example, creating a button is as simple as writing `Button("Click Me") { print("Button clicked!") }`. This approach feels more intuitive and less error-prone. I also explored Xcode's live preview feature, which is a game-changer—it lets you see your UI updates in real-time as you code, making the development process faster and more interactive.  

I learned about some fundamental SwiftUI components, such as `Text`, `Button`, and `VStack` (a vertical stack for arranging views). For instance, combining a `Text` view and a `Button` inside a `VStack` creates a simple, vertically stacked layout. Additionally, I got introduced to state management using the `@State` property wrapper, which allows you to manage local state changes effortlessly. For example, a `Toggle` component can be bound to a `@State` variable like `@State private var isOn = false`, and SwiftUI automatically updates the UI when the state changes. Overall, Day 1 gave me a solid foundation in SwiftUI's core concepts, and I’m excited to explore more advanced topics in the coming days.  



