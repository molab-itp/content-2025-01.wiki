Hey, everyone! I am Taskin, junior from NYU Abu Dhabi. 

I have used C++ as a part of my course but not in an intense level. I also did Java in P5.js coding, mostly for fun and class. 

My favorite mobile app is Duolingo or Elevate. I liked their UX and it's easy to use. 

I still need to think a bit for my final project but I want to work on apps that can be used for accessibility and learning. 

Here I have been developing my notion page with a bit of details of what I learn during the course, I plan to make it more structured to publish as an all in one stop for swift programming. As a learner, I am enjoying my time learning swift. 
 
[Taskin's Swift Journey ](https://www.notion.so/iOS-development-1a73063f1a208052bbfcda416e41e56b) 

## Day 1: Introduction to Swift and iOS Development 

### Today marked my first experience with iOS development using Swift. I explored the basics of Swift programming, set up my development environment, and wrote my first Swift code. I also navigated Xcode, learned about Swift Playgrounds, and familiarized myself with Apple's documentation and Swift's syntax. This class was a combination of basic understanding and hands-on practice. 

## What I Learned

### 1. Setting Up the Development Environment**

- Installed **Xcode** and set up a new Swift playground.
- first time working and seeing what is the difference between playground and project. 
- Explored **Xcode Interface**: project navigator, editor, utilities panel, and debug console.
- Learned how to use **Swift Playgrounds** to test small code snippets interactively.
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

- Functions can return values and take parameters.
- String interpolation is done using `\()`.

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

1. **Opened Xcode** and created a new **Single View App** project.
2. **Designed UI** using Interface Builder:
    - Added a Label (`UILabel`) and a Button (`UIButton`).
    - Created constraints using Auto Layout.
3. **Connected UI to Code:**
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

