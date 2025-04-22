# My Version of Final Project: My Project Link: 

### https://github.com/TaskinRe/Molab-2025-01-Taskin/tree/main/Health_Final%20Project



Hey, everyone! I am Taskin, junior from NYU Abu Dhabi. 

I have used C++ as a part of my course but not in an intense level. I also did Java in P5.js coding, mostly for fun and class. 

My favorite mobile app is Duolingo or Elevate. I liked their UX and it's easy to use. 

I still need to think a bit for my final project but I want to work on apps that can be used for accessibility and learning. 


_Here I have been developing my notion page with a bit of details of what I learn during the course, I plan to make it more structured to publish as an all in one stop for swift programming. As a learner, I am enjoying my time learning swift. [Taskin's Swift Journey](https://www.notion.so/iOS-development-1a73063f1a208052bbfcda416e41e56b)_

## Day 1: Introduction to Swift and iOS Development 

### Today marked my first experience with iOS development using Swift. I explored the basics of Swift programming, set up my development environment, and wrote my first Swift code. I also navigated Xcode, learned about Swift Playgrounds, and familiarized myself with Apple's documentation and Swift's syntax. This class was a combination of basic understanding and hands-on practice. 

## What I Learned

### 1. Setting Up the Development Environment

- Installed **Xcode** and set up a new Swift playground.
- first time working and seeing what is the difference between playground and project. 
- Explored **Xcode Interface**: project navigator, editor, utilities panel, and debug console.
- Learned how to use Swift Playgrounds to test small code snippets interactively.
- Professor helped to cloned my class GitHub repository and ran the initial sample project.

### **2. Basic Swift Syntax**

I started by understanding Swift’s syntax, which is clean and easy to read. Key takeaways:

### **Variables and Constants**

```
let constantValue = 10 // Immutable
var variableValue = 20  // Mutable
variableValue += 5
```

- Constants (`let`) cannot be changed, while variables (`var`) can.
- Type inference allows defining variables without explicitly stating types.

### **Data Types and Optionals**

```
var name: String = "John Doe"
var age: Int = 25
var isStudent: Bool = true
var optionalValue: String? = "Optional String"
```

- Swift has strong type safety.
- Optionals (`?`) indicate a value that might be `nil`. Used `if let` and `guard` to safely unwrap them.

### **Functions in Swift**

```
func greet(name: String) -> String {
    return "Hello, \(name)!"
}
print(greet(name: "Alice"))
```

### **3. Control Flow and Loops**

Swift provides familiar control structures:

```
for number in 1...5 {
    print("Number: \(number)")
}
```

- Learned about `for-in`, `while`, and `repeat-while` loops.
- Implemented a `switch` case with pattern matching.

### **4. Object-Oriented Concepts in Swift**

Explored class-based and struct-based approaches:

```
class Car {
    var brand: String
    var year: Int

    init(brand: String, year: Int) {
        self.brand = brand
        self.year = year
    }

    func carDetails() -> String {
        return "Car: \(brand), Year: \(year)"
    }
}

let myCar = Car(brand: "Tesla", year: 2023)
print(myCar.carDetails())
```

- Classes support inheritance, while structs do not.
- `init` is the initializer.
- `self` keyword is used for referring to properties inside the class.

### **5. First Hands-On iOS App: A Simple Counter**

Reference: Code from Chatgpt 
I created a basic iOS app that increments a counter when a button is clicked. The steps:

1. Opened Xcode and created a new Single View App project.
2. Designed UI using Interface Builder:
    - Added a Label (`UILabel`) and a Button (`UIButton`).
    - Created constraints using Auto Layout.
    - Used `@IBOutlet` to reference the label.
    - Used `@IBAction` to handle button clicks.

**Code Implementation:**

```
import UIKit

class ViewController: UIViewController {
    @IBOutlet weak var counterLabel: UILabel!
    var count = 0

    @IBAction func incrementCounter(_ sender: UIButton) {
        count += 1
        counterLabel.text = "Count: \(count)"
    }
}
```

- `@IBOutlet` connects UI elements to code.
- `@IBAction` allows the button to trigger actions.
- `count` updates the label dynamically.

### **6. Debugging and Running the App**

- Ran the app on the iOS **Simulator**.
- Used **print()** statements and Xcode’s debug console to check variable values.
- Tested UI interactions and fixed minor layout issues.

## **Challenges Faced & Solutions**

1. **Understanding Auto Layout:** Initially struggled with placing elements dynamically, but resolved it by using Stack Views and Constraints properly.
2. **Unwrapping Optionals:** Encountered `nil` crashes when force-unwrapping optionals. Fixed by using `if let` and `guard let`.
3. **GitHub Syncing Issues:** Faced authentication issues while pushing code, resolved by configuring SSH keys and using **Xcode's Source Control** tab.
4. **Needed to understand:** How each of these elements works in swift and felt they have similarities with other programming concepts but some of the stuff are differently used. 

##  Day 2 & 3: Diving into SwiftUI & GitHub Basics 

_Even tho I have used Github before, I haven't work intensely in it, so this time I needed to work on more to understand how to run codes from the page on GitHub Desktop using the finder, as I was directly using 'Open in Xcode' which didn't work. _

_Today, I focused on learning SwiftUI, a declarative framework for building user interfaces in iOS, and also gained foundational knowledge of GitHub for version control. My primary resource was Paul Hudson’s [100 Days of SwiftUI](https://www.hackingwithswift.com/100/swiftui), which provided structured lessons, hands-on projects, and challenges. Additionally, I explored GitHub fundamentals through YouTube tutorials and practical exercises._ 

- Explored **pull requests (PRs)** and how to merge code.
- Used **.gitignore** to prevent unnecessary files from being pushed.
- Connected my Xcode project to GitHub for direct version control.
- I got this video recommendation from my Robotics class, I watched the [Git Control Video](https://www.youtube.com/watch?v=CvUiKWv2-C0) from YouTube to practice. 

### **3. How I Applied Today’s Learning to My Portfolio**

Since my goal is to document and showcase my progress in Notion, I structured my portfolio as follows:

**My Portfolio Structure:**

To maintain a professional and well-documented portfolio, I structured my work as follows:

### **📂 Projects**

Each project has its own dedicated page that includes:

- **Project Description** – An overview of the app or feature.
- **Technologies Used** – Swift, SwiftUI, GitHub, etc.
- **Screenshots & GIFs** – Visual previews of the project.
- **Code Snippets** – Important implementations explained.
- **GitHub Repository Link** – Direct access to the codebase.

### **Learning Journal**

This journal documents my day-to-day learning, including:

- **Daily Logs** – A structured record of lessons, challenges, and achievements.
- **Key Takeaways** – Summaries of new concepts learned.
- **Challenges & Solutions** – How I overcame difficulties in coding & GitHub.

### **🔗 GitHub Integration**

- Automatically updates my latest commits and repositories.
- Displays pull requests, branches, and code contributions.
- Documents my progression in open-source contributions.

---

### **Introduction to SwiftUI**

_SwiftUI is a user interface (UI) toolkit that allows developers to design apps for Apple platforms using a declarative approach. This means that developers describe how the UI should look and behave, and SwiftUI figures out how to make it happen._ 


Key takeaways from the SwiftUI lessons:

- **Declarative Syntax**: UI is described in code using structs and modifiers.
- **UI Basics**: Learning how to structure SwiftUI views using Stacks, Modifiers, and Previews.
- **View Composition**: UI is structured in reusable components.

### **Basic SwiftUI Example**
import SwiftUI

struct ContentView: View {
    @State private var counter = 0

    var body: some View {
        VStack {
            Text("Counter: \\(counter)")
                .font(.largeTitle)
                .padding()

            Button("Increase Count") {
                counter += 1
            }
            .padding()
            .background(Color.blue)
            .foregroundColor(.white)
            .clipShape(Capsule())
        }
    }
}

## **Challenges Faced & Solutions**

1. **SwiftUI Previews Not Loading:** Fixed by resetting Xcode’s canvas (`Option + Command + P`).
2. **Git Authentication Issues:** Configured SSH keys to avoid repeated login prompts.
3. **Dealing with Merge Conflicts in GitHub:** Encountered conflicts when pushing from multiple devices. Resolved by pulling changes first (`git pull origin main --rebase`) before pushing.
4. **Understanding Modifier Order in SwiftUI:** Initially, some modifiers didn't apply as expected. Learned that order matters—padding before background behaves differently than background before padding.
5. **Branching Strategy for GitHub:** Had difficulty structuring branches for features. Researched best practices and adopted the **Git Flow** strategy to separate development, feature, and main branches.

---

## **Next Steps**

- Finish Class Homework!
- Implement **animations & transitions** in SwiftUI.

---

## Day 04 to Day 07: Working on Homework Solutions and Learning

I worked on understanding _Function declaration, parameters, return values_.

Today, I explored how functions work in Swift, focusing on function declaration, parameters, and return values. I referred to [Swift by Sundell](https://www.swiftbysundell.com/articles/the-power-of-loops-in-swift/) to understand structured programming and how Swift enforces type safety through explicit parameter and return types. I also started learning about functions in Swift using [Apple’s Swift Documentation](https://developer.apple.com/documentation/swift/functions). A function in Swift is a reusable block of code that performs a specific task. According to Apple’s documentation, “Functions are self-contained chunks of code that perform a specific task.”

I implemented a function createFlowerArt(petalSize:) to generate a flower pattern using emojis. This function accepts an integer petalSize to control the structure of the flower. Writing this function helped me understand how functions work with parameters and return values. The function returns a string representing the flower art. 

### Exploring what are the differences between swift and python? 

Today, I explored how loops and functions work in Swift while drawing comparisons with Python. In Swift, functions are declared using the func keyword, followed by the function name, parameters, return type, and body. For example, my function createFlowerArt(petalSize:) takes an integer argument and returns a string representation of a flower using loops and emoji characters. In Python, functions are defined using def, and indentation is crucial instead of curly braces {} used in Swift. Both languages allow parameters and return values, but Swift enforces type safety, meaning I must explicitly define parameter and return types, whereas Python dynamically handles types.

Loops in Swift work similarly to Python but have some key differences. A for loop in Swift uses for i in 0..<petalSize {}, which is similar to Python’s for i in range(petal_size):, but Swift’s range operator (..<) is exclusive, meaning it doesn’t include the upper bound, while Python’s range() function does by default. Additionally, Swift requires explicit variable declarations (var or let), whereas Python dynamically assigns values. One similarity is that both languages use loops to iterate over sequences, such as strings and lists. Coming from Python, I found Swift’s strict typing challenging but beneficial for preventing runtime errors. 

### Summarying Up: 

Type Enforcement in Swift: Unlike Python, Swift enforces static typing, which required explicit type declarations when defining functions and variables.

Loop Syntax Differences: Swift uses ..< for exclusive ranges and ... for inclusive ranges, whereas Python's range() excludes the upper bound by default.

String Manipulation Approaches: Python allows direct string repetition using *, whereas Swift relies on String(repeating:count:).

**_Building upon my understanding of functions, I explored loops to generate text-based patterns. Using Swift’s for loops and the String(repeating:count:) method, I created a flower-like structure:_**

`let petalSize = 5`
`var flowerArt = ""`
`for i in 0..<petalSize {`
    `flowerArt += String(repeating: " ", count: petalSize - i)`
    `flowerArt += String(repeating: "*", count: i * 2 + 1) + "\n"`
`}`
`print(flowerArt)`

This implementation required careful manipulation of spaces and characters to ensure alignment. The loop iterates from 0 to petalSize, generating petals with spaces for symmetry.

I referred to [Hacking with Swift](https://www.hackingwithswift.com/read/0/3/strings-in-swift) for my knowledge of string concatenation and formatting. Swift allows seamless string manipulation:

`var message = "Swift is "`
`message += "powerful!"`
`print(message)  // Output: Swift is powerful!`

In my implementation, I used += for concatenation to build flowerArt dynamically. Newline characters (\n) to structure the output.
String(repeating: " ", count:) to adjust spacing for visual alignment. Very easy to understand and very basic. Didn't face any challenges yet. I felt aligning the petals required precise space management and the `PlaygroundPage.current.liveView = label`enabled visualization in a Swift Playground. 

## Second Week: Day 08_Day 10 

## Documentation in Github/Notion: 

### **Markdown Guide – Improving Documentation**

Since documenting my progress is an essential part of learning, I refer to the [*[Markdown Guide](https://www.markdownguide.org/)*](https://www.markdownguide.org) to structure my notes effectively. Using proper Markdown syntax, I improved the readability of my learning journal by formatting code snippets, creating headings, and organizing my reflections neatly. This also helped in preparing my class wiki page with well-structured notes and explanations. 

## Study from resources: 

Optional Binding – Understanding Safe Unwrapping

Optionals were initially challenging, but through practice, I became more comfortable with optional binding techniques like if let and guard let. These methods ensure that values are safely unwrapped before being used, reducing runtime errors. For instance, I applied guard let in a function that loads text from a file, ensuring that the file path exists before proceeding. This proactive approach to handling missing values helped me write safer and more predictable code.

Unwrap App – [Reinforcing Concepts Through Practice](https://apps.apple.com/us/app/unwrap/id1440611372)

To test my understanding, I used the Unwrap app, which provided interactive exercises and quizzes on Swift basics. The hands-on approach reinforced key topics such as loops, optionals, and error handling. The instant feedback helped me correct mistakes and solidify my grasp on Swift’s syntax. Through coding challenges, I improved my ability to write clean and efficient Swift functions, especially in handling optional values and iterating over collections. 

Day 11- Day 14: 

## Homework Solving: 

_The task was to create a 1024x1024 image using ASCII text-based techniques or UI rendering methods._

Researched how ASCII image generation works and implemented my own version by iterating over pixel data and mapping brightness to symbols.To load an ASCII text file from our class resource/sample app's bundle in Swift, I used the url(forResource:withExtension:) method provided by the Bundle class. This method retrieves the file URL for the specified resource, allowing us to access and read its contents.

Once I successfully loaded the ASCII text, the next challenge was converting it into a renderable image. I decided to use NSAttributedString for text styling and UIGraphicsImageRenderer for image rendering. I struggled with determining the correct image dimensions. The solution was to use boundingRect(with:options:context:) to dynamically calculate the text’s size before rendering. 



## Handling Deprecated Methods

While working with file reading, I encountered a warning stating that String(contentsOf:) was deprecated in iOS 18. To resolve this, I referred to Apple’s latest [Swift documentation](https://developer.apple.com/documentation/swift/string) and updated my code to use String(contentsOf:encoding:), which is the recommended approach for loading text files now. I asked Chatgpt to teach me about this difference and how to use it in my code. This helped me ensure future compatibility and avoid potential runtime issues.

Improving Error Handling in File Loading

Initially, I did not handle errors properly when trying to read a file, which made debugging difficult. To address this, I referred to Hacking with Swift’s Error Handling Guide and learned about Swift’s do-catch blocks. I then modified my code to wrap the file loading process in a do-catch block so that any errors could be caught and printed, making debugging much easier. 

I also tried to work more on graphics. To begin, I explored how Swift handles image rendering, particularly through Core Graphics and SwiftUI. My main challenge was understanding how to dynamically create and manipulate images rather than just displaying static ones. Through Apple’s official documentation on Core Graphics ([docs.swift.org](https://developer.apple.com/documentation/coregraphics/)), I learned that UIGraphicsImageRenderer is a memory-efficient way to generate images programmatically. This was crucial because working with large image sizes (1024x1024 pixels) can quickly consume resources.

I experimented with drawing simple shapes and patterns using CGContext. Initially, I struggled with setting up the correct coordinate system, but after some testing, I realized that UIKit uses a flipped coordinate system (origin at the top-left), whereas Core Graphics typically uses a bottom-left origin. Adjusting for this was necessary to ensure my drawings appeared as expected. 

## Day 15-17:

### _Working More on Image Rendering_

While starting to do my work, one of the first roadblocks was forgetting to import PlaygroundSupport, which resulted in the image not rendering correctly in the Swift Playgrounds environment. Through SwiftUI documentation and video tutorials, I realized that PlaygroundPage.current.setLiveView() is necessary for interactive previews. 

This time, I used ChatGpt to learn faster. I also used ChatGPT to clarify complex SwiftUI concepts. When I first started working with Canvas in SwiftUI, I struggled to understand how the drawing context worked. ChatGPT also helped me refactor and optimize my SwiftUI code. For example, in my initial version, I was manually defining colors in an array. I asked ChatGPT, "How can I make my color selection more dynamic?" and learned about using Swift’s built-in .random() with predefined SwiftUI colors. Instead of just searching for pre-existing examples, I experimented with different questions like, 

"How does SwiftUI’s Canvas differ from using Shape structs?"
"What’s the best way to apply color fills and strokes in Canvas?" 



## Day 17-20: 

Today, I encountered issues displaying the generated ASCII image in my Xcode playground. Initially, I forgot to import PlaygroundSupport, which resulted in an error preventing the image from rendering. This was a simple fix, but it reinforced the importance of ensuring that all necessary frameworks are imported at the start of a Swift file.

Once I resolved that issue, I noticed that the image was rendering at an unexpectedly small size. At first, I suspected the issue was related to how I set up the UIImageView’s frame. However, after reviewing resources like Hacking with Swift, Apple’s SwiftUI documentation, and online SwiftUI discussions, I learned about an alternative approach: using GeometryReader. This SwiftUI view allows flexible sizing without needing to specify an exact frame size, which helped solve the scaling issue.

Additionally, I incorporated .onAppear in my SwiftUI code to aid debugging, allowing me to confirm when the image rendering process was completing successfully. A useful video I found on Xcode tips and SwiftUI debugging (from [this playlist](https://www.youtube.com/watch?v=oNAj6aIU7tk&list=PL8seg1JPkqgEM8oeVghYq_-Go1pVhTGko&index=2)) gave me insights into better debugging techniques. 

Additionally, I experimented with LinearGradient to enhance the visual aesthetics by creating a vibrant background. Another important learning moment came when I worked with Canvas to draw random shapes within a grid structure. Referencing Hacking with Swift and GitHub repositories showcasing SwiftUI examples, I understood how to use Path for drawing lines, circles, and rotated rectangles while randomly assigning colors.

To further solidify my understanding, I explored project-based learning resources like Hacking with Swift and its 100 Days of SwiftUI challenge, which provided practical exercises for implementing UI components effectively. 


## Day 25: March 03

Started to learn more about the view state, addressing how to encapsulate view-specific data within app’s view hierarchy to make the views reusable. I started to learn how to add custom fonts into the Xcode projects, resources taken from [apple documentation applying-custom-fonts-to-text](https://developer.apple.com/documentation/swiftui/applying-custom-fonts-to-text/) 

Found this good article on Medium while searching about Navigation Stack, [NavigationStack vs NavigationView in SwiftUI] (https://blog.stackademic.com/navigating-the-future-understanding-navigationstack-vs-navigationview-in-swiftui-4fb144132e87) Learned about App Storage while working on the Week 05 homework, App Storage is mainly a storage that saves user data even after the app is closed (persists between launches). 

Stores values in UserDefaults (Apple’s built-in key-value storage).
Ideal for small data like usernames, preferences, theme settings.

### Day 26: March 05

The Bubble Level app introduced me to working with the CoreMotion framework, which allows access to real-time accelerometer data. By analyzing x, y, and z-axis values, I understood how to measure the tilt of a device and translate it into a user-friendly visual indicator. The Seismometer app further extended this knowledge by interpreting motion data to detect vibrations. These exercises reinforced how sensors can be integrated into applications, and I learned how to efficiently process and visualize real-time motion data using SwiftUI.

### Day 27: March 10

I expanded my knowledge by working with Core Data and Codable structs for structured and scalable data storage. Understanding how SwiftUI interacts with Core Data. I also explored file management techniques, particularly how to read and write JSON files using Swift’s Codable protocol. This is particularly useful for applications that handle structured data but don’t necessarily require a full database solution.

I tried to work on my homework, but had trouble understanding how to properly implement Codable for classes with @Published properties. Later on I studied about enum-based categorization system which is a programming approach that uses Swift's enumeration (enum) type to create a structured and type-safe way to categorize data. 

One of the most valuable skills I acquired was implementing data persistence using Swift's Codable protocol. The process involved:

Creating model structures that conform to both Identifiable and Codable
Implementing custom encoding/decoding for @Published properties
Using FileManager to interact with the file system
Creating generic save/load functions for reusability.

### Day 28: March 14

Did a little bit of study on phase animator. A phase animator in SwiftUI is a technique that allows for smooth transitions between states by defining multiple intermediate phases. Unlike simple .animation() functions, which handle only one state change at a time, phase animators enable multi-step animations where UI elements transition through multiple predefined phases. One of the most interesting discoveries was how animations can be paused and resumed using UIViewPropertyAnimator. This is something I hadn't considered before—most of my animations had been linear and time-bound, meaning they would play once and finish. 

### Day 29: March 18

Survived midterm week. couldn't study much for Swift, but we start today! went through my class mates's code and learned how to do image handling. 

### Day 30: March 20

I went back to study about the [Audio Kit ](https://github.com/AudioKit/Cookbook) that I didn't complete properly but felt important. I liked the modularity of this App. Every recipe sets up its own AudioKit engine using a simple node-based structure. For example, a basic oscillator signal chain looks like this:

`let engine = AudioEngine()`
`let oscillator = Oscillator()`
`engine.output = oscillator` 

The Reusable Components/ folder contains SwiftUI widgets (like waveform views, sliders, and buttons) that are shared across multiple recipes. This reduces redundancy and improves maintainability. These components are styled and coded to be platform-compatible and visually consistent. I had to learn more about MIDI, but I am not planning to work on any music based projects I moved forward with other modules. 

### Day 31: March 21

Had to catch up with the skipped parts. Week 08, Video Media

This week my main Plan is to do practice some ideas that I have in my mind with Swift Images and Video. I reviewed the provided Instafilter project and, I carefully studied its implementation to understand how image selection and processing work in SwiftUI. The project uses PhotosPicker from the PhotosUI framework to enable users to select a photo and then process it using Core Image filters. I focused on the asynchronous loading aspect, which ensures that the UI remains responsive even when handling high-resolution images. By analyzing this code, I learned about Swift’s async/await mechanism and how it is effectively used to fetch image data without blocking the main thread.

Next, I moved on to the PhotoPickBlender project provided by the professor. This project demonstrates blending two images using image segmentation with the Vision framework. In this assignment, the key component was the use of VNGeneratePersonSegmentationRequest to generate a segmentation mask for isolating the subject from the background. 

## Day 32: March 22

As a part of my preparation to HackPrinceton, I wanted to use my ideas of the final project of this class. While working on this project, I spent a good amount of time learning how health-related APIs work — mainly Apple HealthKit, but I also looked into Fitbit and others out of curiosity. At first, it was honestly a bit overwhelming. HealthKit felt super closed off unless you really understood how to request the right data and structure your permissions properly. But once I got it working (especially step count, heart rate, and energy burned), it felt really powerful. Being able to pull actual health data from the device and then use it to trigger feedback or change the UI in real-time felt like building something genuinely responsive and meaningful.

I also tested a few things on my iPad and realized that while Apple says HealthKit isn’t supported there, it sometimes still works — probably because of iCloud syncing or shared health data between devices. That was a cool discovery I didn’t expect. Looking into Fitbit's API gave me a broader idea of how third-party APIs work too — especially how data is fetched from the cloud using things like OAuth, which was very different from the on-device style of HealthKit.

Overall, I feel like I understand a lot more now about how health data flows, what kinds of insights we can build from it, and what it means to build something that responds to a user’s activity in real time. It definitely made me think more about how I could apply this to future HCI projects — like designing nudges, visual feedback, or even interactive health dashboards that adapt to someone’s day.

## Week 10: April 12

Started to learn about Firebase and after the class, come to know firebase have released a new Firebase Studio Agent that can build an app with prompt, didnt check it out yet but would love to see how it works. I also checked the SpeakUp App to ;earn how is the transcribing working. 

## Week 10: April 13

Tried the firebase agent, but it couldn't help much. So I went back to resources given by Professor to read and implement. I also worked with Firebase hands on to handle data on the backend. I used Firebase to store and sync user-related data, and I really liked how easy it was to set up authentication and real-time database updates. It saved me a lot of time, especially compared to setting up a full backend from scratch. The integration with SwiftUI wasn’t always perfect out of the box, but I got used to how Firebase handles listeners and data snapshots

***



# Final Project Documentation:

***

Overview

HealthGuard addresses critical gaps in healthcare by combining state-of-the-art speech-to-text technology, secure document handling, and innovative data sharing with intelligent, personalized health insights. The app is particularly designed to help underserved communities, reduce medical errors, and streamline patient-provider communication—all while prioritizing data security and user privacy through HIPAA-compliant practices. 

Built for iOS using SwiftUI, HealthGuard integrates advanced features such as real-time medical transcription, secure medical record management, QR code-based health profiles, and AI-driven guidance to empower users with accessible, life-saving health information. 

1. Medical Transcription
During doctor visits, the app records conversations and turns speech into written text. It also simplifies complicated medical terms so that everyone can understand what’s being discussed. The recorded audio and transcriptions are stored securely.

2. Medical Record Management
Users can upload, organize, and view their medical documents easily. HealthGuard keeps a central record of your health history while protecting your personal information using industry-standard encryption methods.

3. QR Code Health Profile
With just one tap, you can generate a QR code that contains your key health information, like allergies, blood type, and current medications. This QR code can be quickly shared with healthcare providers, especially in emergencies.

4. Health Guidance
By simply entering symptoms or setting medication reminders, the app offers clear instructions and recommendations. HealthGuard helps you stay on track with your health routine and remind you when it’s time to take your medications.

Started with UI designing and kind of done with Ideation. 



 
