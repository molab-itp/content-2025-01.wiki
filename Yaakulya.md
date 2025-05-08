### Final Project Prototype - Week 12-14

[Wroked on Final Project](https://github.com/yaakulya123/DeepCure1) 



### Final Project Prototype - Week 11

[Created a new repo and added project details there!](https://github.com/yaakulya123/DeepCure/tree/main)


### Final Project Dashboard - Week 10

![image](https://github.com/user-attachments/assets/0f185aa4-d685-42ed-afde-8380107a9770)



### Week 06 Homework 

I worked on Week 4 and Week 5's unfinished features, now they are updated! 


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

### Day 54: Book Creation, Custom Controls, and Data Retrieval

Today I continued Project 11 "Bookworm" by implementing three essential SwiftUI techniques. First, I constructed the Core Data book creation system using a form-based approach with `TextField`, `TextEditor`, and `Picker` components all bound to state variables: `@State private var title = ""`, `@State private var author = ""`, etc. These state properties seamlessly connect to the Core Data model through the managed object context: `@Environment(\.managedObjectContext) var moc` which provides the crucial bridge between SwiftUI's declarative views and persistent storage. The centerpiece of today's implementation was a custom star rating component using SwiftUI's powerful composition model. I created `struct RatingView: View { @Binding var rating: Int }` with customizable properties for maximum flexibility: `var label = ""`, `var maximumRating = 5`, `var offImage: Image?`, etc. This demonstrates how SwiftUI enables clean extraction of reusable UI elements while maintaining bidirectional data flow through `@Binding`. The internal implementation leverages `ForEach` with `onTapGesture` modifiers to create interactive star selection with appropriate foreground colors for visual feedback.

For displaying the book collection, I implemented `@FetchRequest(sortDescriptors: []) var books: FetchedResults<Book>` which automatically queries the Core Data store and updates the UI when changes occur. This powerful property wrapper eliminates the need for manual query code or refresh logic while maintaining a clean architectural separation. I combined this with a `List { ForEach(books) { book in ... } }` structure to create a dynamic, responsive interface that reflects the current database state. A key challenge emerged with the star rating component where SwiftUI's default row behavior caused all stars to trigger simultaneously. I resolved this by adding `.buttonStyle(.plain)` to the HStack container, forcing SwiftUI to treat each button independently rather than treating the entire row as tappable. This demonstrates the importance of understanding SwiftUI's built-in behaviors and how to adjust them for custom interaction patterns. To complete the data flow cycle, I implemented a sheet presentation system using `@State private var showingAddScreen = false` and `.sheet(isPresented: $showingAddScreen) { AddBookView() }` combined with environment-based dismissal: `@Environment(\.dismiss) var dismiss`. This creates a modal presentation flow that properly manages view lifecycles while maintaining clean separation between view components. Today's implementation showcases how SwiftUI's declarative syntax and property wrappers create a cohesive system for building sophisticated interfaces with persistent storage integration.


### Day 53: Custom Components, Type Erasure and Core Data Integration

Today I began Project 11 "Bookworm" with implementation of three critical SwiftUI concepts. First, I explored custom components using the powerful `@Binding` property wrapper via `struct PushButton: View { @Binding var isOn: Bool }` which enables bidirectional data flow between parent and child views allowing child views to modify state owned by parent views :antCitation[]{citations="f7c60a5a-f64e-4179-9d68-1c8bf32f7d7a"}. This approach eliminates redundant state synchronization while maintaining proper architectural boundaries. For handling device-specific layouts, I implemented type erasure with `AnyView` to resolve Swift's strong type system constraints: `@Environment(\.horizontalSizeClass) var sizeClass; var content: AnyView { sizeClass == .compact ? AnyView(VStack { ... }) : AnyView(HStack { ... }) }` creating responsive interfaces while evading type conflicts allowing size class adaptation without verbose conditional logic :antCitation[]{citations="bcedb5d4-b87b-40f6-bbe3-81580571a8c8"}. 

The core advancement came through Core Data integration, implemented via a dedicated controller class: `class DataController: ObservableObject { let container = NSPersistentContainer(name: "Bookworm") }` with environmental injection: `.environment(\.managedObjectContext, dataController.container.viewContext)` making the managed object context available throughout the application :antCitation[]{citations="49c22bcc-e835-4792-a0e2-bbb54d4b7133"}. Database initialization was handled with performance considerations: `init() { container.loadPersistentStores { description, error in ... } }` which asynchronously loads data while handling potential failures instead of forcing synchronous loading that would block the main thread :antCitation[]{citations="316409ff-091d-415b-9b50-b2e5d07f4f4b"}. For practical data manipulation, I implemented `@Environment(\.managedObjectContext) var moc` and `@FetchRequest(sortDescriptors: []) var students: FetchedResults<Student>` which establish the bridge between SwiftUI's declarative interface and Core Data's persistent storage system allowing immediate binding of database records to UI elements :antCitation[]{citations="ebb171ec-2e3b-4f4c-9d8f-cc5daa87c0ea"}. Today's implementation demonstrated the seamless fusion of SwiftUI's modern property wrapper system with Apple's established persistence framework, providing a robust foundation for the book-tracking application while maintaining clean separation between interface and data concerns.



### Day 52: Implementing Advanced Validation and Architectural Refactoring

Today I completed Project 10 by implementing three significant challenges that enhanced both functionality and architecture of the Cupcake Corner application. First, I strengthened form validation by extending String with a custom property: `extension String { var isReallyEmpty: Bool { return self.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty } }` which prevents users from submitting forms with whitespace-only fields when validating address fields that previously would accept pure whitespace as valid input :antCitation[]{citations="6df759bb-71bf-4d0c-946f-b6127374647a"}. For error handling during network communication, I implemented comprehensive failure management using state variables: `@State private var errorMessage = ""` and `@State private var showingError = false` coupled with a catch block in the Task: `catch { errorMessage = "Order failed: \(error.localizedDescription)"; showingError = true }` and presenting alerts conditionally: `.alert("Order Failed", isPresented: $showingError) { Button("OK") {} } message: { Text(errorMessage) }`. This approach provides meaningful feedback rather than silently failing when network connectivity issues occur for example when there is no internet connection, which could be tested by disabling WiFi :antCitation[]{citations="fd38a3cd-8e28-4516-8510-cf51ef59ae8d"}. 

The architectural refactoring challenge involved converting from a class-based model to a struct-with-wrapper pattern using `@dynamicMemberLookup`: `class SharedOrder: ObservableObject { @Published var data = Order(); subscript<T>(dynamicMember keyPath: KeyPath<Order, T>) -> T { data[keyPath: keyPath] } }` which maintains a clean separation between data model and Observable behavior creating an ObservableObject class wrapper around a struct that gets passed around :antCitation[]{citations="8142199e-e103-445d-9f76-70b6f6ca3256"}. This implementation pattern solves the Codable-Published conflict by encapsulating all Codable functionality within the struct while the wrapper class handles only observation mechanics.


### Day 51: Network Communication and Codable Implementation

Today I finalized the Cupcake Corner application by implementing network communication features and addressing Codable compatibility with ObservableObject. I resolved the conflict between SwiftUI's @Published property wrapper and Codable protocol by implementing a custom CodingKeys enumeration: `enum CodingKeys: CodingKey { case type, quantity, extraFrosting, addSprinkles, name, streetAddress, city, zip }` which specifies exactly which properties should be encoded/decoded during JSON conversion :antCitation[]{citations="42731db9-3a66-471a-b00f-36e229430ea1"}. The manual implementation required two critical methods: `encode(to:)` which writes each property to its corresponding container key using a series of `try container.encode(property, forKey: .keyName)` calls, and a `required init(from:)` initializer that reverses this process effectively bypassing the property wrapper limitations :antCitation[]{citations="ad2185e5-bec5-40ae-a982-72ecb78f3cf6"}. For HTTP communication, I utilized URLSession's async/await API approach through the `upload(for:from:)` method, creating a properly configured URLRequest with appropriate headers: `request.setValue("application/json", forHTTPHeaderField: "Content-Type")` and `request.httpMethod = "POST"` to specify that we're writing data to a server rather than reading it :antCitation[]{citations="bb4bf7eb-1750-404d-85e5-aa2fa4108608"}. 

To handle network responses properly, I implemented a structured do-catch block with response decoding: `let decodedOrder = try JSONDecoder().decode(Order.self, from: data)` which reconstructs our custom Order type from server-returned JSON demonstrating the bidirectional nature of our Codable implementation :antCitation[]{citations="91f8e749-c224-473c-876d-4e5714beae8e"}. The asynchronous nature of network communication was managed through Swift's modern concurrency system, wrapping the network call within a Task to allow execution from non-async contexts: `Task { await placeOrder() }` as buttons don't natively support async operations :antCitation[]{citations="ee378f6f-675d-42aa-8c25-aa049a157b97"}. For user feedback, I implemented alert presentation controlled by state variables: `@State private var confirmationMessage = ""` and `@State private var showingConfirmation = false` which provide contextual feedback about order status showing personalized confirmation including quantity and type details :antCitation[]{citations="8362fba0-3e92-42e7-9b14-c162e4074137"}. This comprehensive implementation demonstrates the seamless integration between SwiftUI's state management, Swift's advanced concurrency features, and Foundation's networking capabilities, while overcoming the inherent limitations of property wrappers when used with encoding protocols.



### Day 50: Multi-Screen Order Form Implementation in Cupcake Corner

Today I continued the Cupcake Corner project by implementing a multi-screen order form with comprehensive data validation. I constructed a robust data architecture using an `ObservableObject` class with type-specific properties: `@Published var type = 0`, `@Published var quantity = 3`, and toggle states for special requests through property observers: `@Published var specialRequestEnabled = false { didSet { if !specialRequestEnabled { extraFrosting = false; addSprinkles = false } } }`. This architecture established conditional dependency between UI elements where enabling special requests is prerequisite for specific customizations while providing a foundation for the order customization interface :antCitation[]{citations="66fdac00-51a5-42cf-98b7-c85eff4570f1"}. 

For order detail collection, I implemented text field validation using computed properties: `var hasValidAddress: Bool { if name.isEmpty || streetAddress.isEmpty || city.isEmpty || zip.isEmpty { return false } return true }` enabling contextual UI behavior through the `.disabled(order.hasValidAddress == false)` modifier on the checkout navigation link to prevent navigation until all required fields contain data :antCitation[]{citations="e8493c21-9e2a-4951-a01c-914e30e2a455"}. The multi-screen navigation flow was constructed using `NavigationLink` components with object passing, maintaining state consistency through view transitions by passing the shared order instance: `NavigationLink { AddressView(order: order) } label: { Text("Delivery details") }`. For dynamic pricing calculation, I implemented a computed property using multiplication, addition, and conditional logic: `var cost: Double { var cost = Double(quantity) * 2; cost += (Double(type) / 2); if extraFrosting { cost += Double(quantity) }; if addSprinkles { cost += Double(quantity) / 2 }; return cost }`. This approach ensures real-time price updates reflecting all customer selections including base price, quantity adjustments, and additional options :antCitation[]{citations="a40cca6a-7185-408b-8e85-9fdcc1d9ad1c"}. The checkout preview functionality leveraged `AsyncImage` for remote content loading with placeholder states: `AsyncImage(url: URL(string: imageURL)) { image in image.resizable().scaledToFit() } placeholder: { ProgressView() }`. This combined implementation produced a comprehensive order form with proper validation, business logic enforcement, and effective multi-screen navigation while establishing foundations for networking implementation in subsequent project stages.


### Day 49: Networking and Form Validation in Cupcake Corner Project

Today I commenced Project 10, "Cupcake Corner," a multi-screen application requiring critical knowledge of networking and form validation. I implemented `Codable` conformance for `@Published` properties by creating a custom `CodingKeys` enum and manually writing `encode(to:)` and `init(from:)` methods: `enum CodingKeys: CodingKey { case name }`. This approach addressed Swift's limitation where property wrappers like `@Published` don't automatically inherit `Codable` conformance despite their wrapped values being `Codable`-compliant. 

The implementation required precise handling of container values: `try container.encode(name, forKey: .name)`. For network communication, I utilized `URLSession` with async/await syntax to fetch and decode JSON data: `let (data, _) = try await URLSession.shared.data(from: url)`. This pattern eliminated the traditional completion handler approach, simplifying asynchronous network calls while maintaining type safety through Swift's concurrency model. The implementation leveraged the `task()` modifier which handles asynchronous operations within SwiftUI's lifecycle: `task { await loadData() }`. For remote image loading, I employed the `AsyncImage` component which handles image caching and progressive loading with three distinct phases (success, failure, and loading): `AsyncImage(url: URL(string: imageURL)) { phase in /* handle phases */ }`. This approach eliminates manual image download management while providing placeholder content during loading. Form validation was implemented through the `disabled()` modifier with computed properties determining validation status: `var formIsValid: Bool { return !name.isEmpty && email.contains("@") }`. This technique creates non-intrusive validation logic where the interface dynamically responds to input validity without manual state management. The application structure establishes a foundation for subsequent expansion in future lessons, preparing for POST requests, complex form management, and multi-screen navigation with state preservation. 


### Day 48: Expanding Your Horizons - Career Development with Swift

Today marked a significant transition point in my SwiftUI journey as I reached the halfway milestone of the 100 Days challenge. Rather than continuing with code implementation, the curriculum provided an opportunity to explore broader career perspectives through a specialized video presentation. The video explored multiple career advancement paths within the Swift ecosystem, emphasizing specialization options such as UIKit integration, Core Data implementation, networking architectures, and cross-platform development. I found particularly interesting the discussion on `typealias` for creating semantic type definitions to enhance code readability: `typealias CompletionHandler = (Result<[User], NetworkError>) -> Void`. 

The presentation highlighted critical skills for professional Swift development including Git workflow mastery, proper implementation of delegation patterns through protocol extensions, and optimization techniques for view redraw cycles. The discourse on effective portfolio development emphasized creating focused applications demonstrating specialized knowledge rather than unfocused projects spanning multiple disciplines. The exploration of industry metrics for clean code provided concrete reference points: methods under 20 lines, files under 400 lines, and maintaining cyclomatic complexity below 10. Particularly valuable was the examination of alternative SwiftUI architectures beyond the standard MVVM paradigm, including Composable Architecture, The Elm Architecture, and unidirectional data flow systems. This session provided essential context for professional development that extends beyond technical implementation details. The presentation concluded with practical advice on the interview process, emphasizing the importance of communication about architecture decisions, discussing trade-offs between different implementations, and explaining thought processes rather than focusing exclusively on algorithmic solutions. This broader perspective came at an ideal moment in the curriculum, providing strategic direction before embarking on more advanced implementation projects.



### Day 47: Milestone Project - Habit Tracking Application

Today I implemented a habit tracking application as the milestone project combining concepts from Projects 7-9. The core data architecture utilized two primary structures: a `struct Activity: Identifiable, Codable, Equatable` with properties including `id`, `name`, `description`, and `completionCount`; and an `@Observable class Activities` that managed persistence through `UserDefaults`. The implementation required importing `SwiftUI` and `Foundation` frameworks, with particular emphasis on JSON encoding/decoding for data persistence. I implemented the `didSet` property observer on the `items` array to automatically trigger saving whenever the collection changed, encapsulating persistence logic within the data model: `if let encodedData = try? JSONEncoder().encode(items) { UserDefaults.standard.set(encodedData, forKey: "Activities") }`. The view hierarchy consisted of a `NavigationStack` containing a `List` with `ForEach` and `onDelete` modifiers, a detail view accessible through `NavigationLink`, and an Add Activity sheet presented modally. For the detail view, I utilized a mutating function to increment completion counts by locating the activity in the array via `firstIndex(where:)` and then updating the specific instance: `activities.items[index].completionCount += 1`. 

To enhance visual presentation, I employed multiple SwiftUI modifiers including `.font(.headline)`, `.padding()`, `.background(Color.gray.opacity(0.1))`, and `.clipShape(RoundedRectangle(cornerRadius: 10))`. The architectural pattern separated data concerns from presentation logic, creating a scalable foundation for future enhancements. Managing mutable state required careful consideration, particularly when updating the completion count from the detail view, which necessitated passing the shared `Activities` instance by reference using `@State`. This project solidified my understanding of SwiftUI's declarative syntax while demonstrating practical implementation of key iOS development concepts: structured data modeling, state management, navigation patterns, and persistence strategies. The implementation of custom equality operators via static functions (`static func ==(lhs:rhs:)`) provided enhanced control over identity comparison beyond UUID matching, ensuring robust list updates when items changed.

### Day 46: Project 9 Review and Challenges

Today I finalized Project 9 by reviewing SwiftUI drawing techniques and implementing three specific challenges that tested my comprehension of shape creation and animation principles. The first challenge required the creation of an Arrow shape using the Path API. I constructed a Shape protocol implementation with a path function that defined precise geometric points. This exercise demonstrated the mathematical basis of vector graphics and reinforced the relationship between coordinate systems and visual representation. For the second challenge, I enhanced the Arrow shape with animation capabilities by implementing the animatableData property. This modification enabled dynamic transition between different shaft widths, illustrating how SwiftUI interpolates between states during animations without requiring explicit keyframe definitions. The third challenge involved creating a ColorCyclingRectangle with configurable gradient positions. This task extended previous gradient implementations by adding user-controlled parameters for the starting and ending points. The practical application demonstrated how small modifications to rendering algorithms can produce significantly different visual outcomes.

Throughout these implementations, I utilized the proportional measurement approach where dimensions were calculated relative to the containing rectangle. This technique ensures consistent scaling across different device sizes and orientations, a critical consideration for responsive interface design.SwiftUI's declarative approach to graphics proved especially valuable when implementing these challenges. The combination of high-level shape definitions with precise control over rendering details establishes an efficient workflow for creating sophisticated visual components.

### Day 45: More into Navigation Bar Customization in SwiftUI

Today I studied navigation bar customization in SwiftUI. I examined the distinction between fixed positions and semantic placements for toolbar items. Research indicates that using semantic designations such as `.primaryAction` and `.secondaryAction` creates interfaces that adapt appropriately across multiple device types.The application of `ToolbarItemGroup` proved to be an effective method for organizing related interface elements. Implementing `Spacer()` between buttons produces balanced layouts with elements appropriately distributed across the available space. Navigation title editing functionality was also analyzed. The implementation of `navigationTitle($document.title)` enables direct text editing within the navigation interface, eliminating the requirement for separate editing screens.Customization of the back button represents a notable improvement for application usability. The default navigation element can be replaced with more descriptive alternatives when the context demands greater clarity. The programmatic control of toolbar visibility provides enhanced management of the user experience. This feature allows for the selective display of interface elements based on the current application state. A quote from Steve Jobs regarding design philosophy was presented during the lesson: "Design isn't just how it looks, but how it works." This perspective aligns with SwiftUI's approach to navigation design, which prioritizes platform-appropriate behavior.I implemented these navigation customization techniques in a test application. The results demonstrated improved interface consistency across multiple device types without requiring platform-specific code.


### Day 44: Enhancing Navigation with Programmatic Control and State Restoration  

Today, I explored **programmatic navigation in SwiftUI**, focusing on using `NavigationStack` and `NavigationPath` to create more **dynamic and flexible navigation flows**. I also learned how to **save and restore navigation state**, ensuring users can continue where they left off even after closing the app. These concepts are essential for handling deep linking, multi-screen workflows, and persistent user navigation.  

Instead of relying solely on `NavigationLink`, I implemented **programmatic navigation**, allowing navigation to happen **without direct user interaction**. By using a `@State` variable for the path, I dynamically pushed and popped views from the navigation stack, giving me more control over user flow. This method is especially useful in cases where **users need to be redirected after login or when specific app events trigger navigation**.  To improve navigation efficiency, I used **NavigationPath**, which allows for **handling complex data structures dynamically**. Instead of hardcoding destinations, I stored mission IDs inside the navigation stack, making it possible to **navigate directly to a specific mission page dynamically**. This approach is particularly effective for apps with **list-based navigation**, where users browse large datasets and need to access details efficiently.  

Another critical feature I implemented was **returning to the root view programmatically**. By clearing the `NavigationPath`, I was able to pop all views at once and **reset the navigation state instantly**. This technique is particularly useful in logout functionalities or when an onboarding flow needs to restart after completion. Instead of requiring multiple manual navigation steps, users can be sent back to the home screen with a single action.  I also worked on **saving and restoring navigation state using Codable**. By encoding and decoding `NavigationPath`, I ensured that when users reopened the app, they could **resume exactly where they left off** instead of being sent back to the starting screen. This feature is incredibly important for apps with **deep navigation structures**, such as e-commerce platforms where users might browse multiple product categories before making a purchase.  Today’s work on **programmatic navigation and state restoration** reinforced the importance of structuring navigation efficiently for real-world applications. Using `NavigationPath` instead of hardcoded links makes apps more **scalable and dynamic**, while state restoration improves user experience by **maintaining continuity across sessions**. 


### Day 43: More into Navigation  

Today, I started **Project 9**, which focuses on navigation in SwiftUI. Navigation is a crucial part of app development, allowing users to transition between different views and access structured content efficiently. I explored **NavigationLink**, `NavigationStack`, and `navigationDestination()` to build a more modern and scalable navigation system in SwiftUI.  

#### Key Takeaways:  

- **Using NavigationLink for Basic Navigation:**  
  I implemented `NavigationLink`, which creates tappable elements that push new views onto the navigation stack. This works well for **static lists** and simple navigation flows.  

- **Replacing NavigationView with NavigationStack:**  
  Previously, `NavigationView` was the standard for handling navigation, but in **iOS 16+, NavigationStack** is preferred as it provides more flexibility and scalability for deep navigation paths.  

- **Handling Dynamic Destinations with `navigationDestination()`:**  
  Instead of nesting `NavigationLink` inside list items, I used `navigationDestination()` to specify which view should open for a particular data type. This approach is **better for handling dynamic data-driven navigation**, such as opening detailed pages from a list.  

- **Managing Large Navigation Structures:**  
  By structuring navigation properly with `NavigationStack` and `navigationDestination()`, I made it **easier to maintain deep link navigation paths**, ensuring the app remains responsive and user-friendly.  

#### Reflections:  

Navigation plays a **critical role** in enhancing user experience. One of the biggest challenges was ensuring that the navigation worked seamlessly across different screens while keeping the code clean. Switching to `NavigationStack` made navigation **more predictable and manageable**, especially when handling **deep linking and programmatic navigation**. Going forward, I will incorporate **best practices for navigation in my SwiftUI projects**, ensuring that users can move through apps smoothly while maintaining a well-structured codebase.  




### Day 42: Wrapping Up the Moonshot Project  

Today, I completed the **Moonshot project**, which involved final refinements, improving the UI, and ensuring smooth navigation between views. This project helped solidify my understanding of **custom layouts in SwiftUI, Codable data handling, and advanced view customization**.  

#### Key Takeaways:  

- **Refining List Layouts:** I adjusted the way the list of missions and astronauts was displayed using **LazyVStack** inside `ScrollView`. This optimized performance while keeping the layout responsive.  
- **Navigation Enhancements:** I improved the app's navigation by implementing `NavigationStack` instead of `NavigationView`, ensuring a more scalable approach for handling deeper navigation paths.  
- **Customizing Views with GeometryReader:** I further leveraged `GeometryReader` to adjust the way images and text dynamically resized based on screen size, making the UI more adaptive.  
- **Using Codable Efficiently:** The project reinforced how to work with `Codable` structs to decode JSON efficiently, especially when dealing with complex data structures like astronauts and their missions.  

#### Reflections:  

This project pushed me to **think critically about UI design, data handling, and user experience**. One of the biggest challenges was ensuring that the mission details were displayed in an **intuitive and visually appealing manner**. By using `containerRelativeFrame()` and adjusting view modifiers dynamically, I managed to create a cleaner and more adaptable layout. The Moonshot app was an **excellent exercise in merging SwiftUI principles with real-world app structuring**. Moving forward, I feel more confident in handling **larger projects that involve complex navigation, structured data, and dynamic layouts**.  



### Day 41: Completing the Moonshot App  

Today, I finalized the **Moonshot app** by incorporating additional views and establishing navigation between them. This process deepened my understanding of creating custom layouts in SwiftUI, particularly through the use of `containerRelativeFrame()` to precisely control view sizing.  

#### Key Learnings:  

- **Merging Data Structures:** I tackled the challenge of integrating separate data sets—astronaut and mission information—by merging `Codable` structs. This approach is transferable to various scenarios where combining distinct data sources is necessary.  

- **Custom Layouts with `containerRelativeFrame()`:** Utilizing `containerRelativeFrame()` allowed me to define view sizes relative to their container, enabling more flexible and responsive designs.  

- **Implementing `ScrollView`:** Incorporating `ScrollView` facilitated the display of content that exceeds the visible area, enhancing the user experience by allowing smooth scrolling through extensive information.  

#### Reflections:  

Taking the time to explore different design possibilities and refine layouts has proven invaluable in enhancing my SwiftUI skills. As astronaut John Glenn aptly said, *"I suppose the quality in an astronaut more powerful than any other is curiosity—they have to get to some place nobody's ever been."* Embracing this mindset has been instrumental in my learning journey. Completing the Moonshot app has not only solidified my understanding of SwiftUI's layout capabilities but also prepared me to tackle more complex projects in the future.  



### Day 40: Building a Simple Expense Tracker  

Today, I worked on building a **simple expense tracker** app in SwiftUI. Following the project, I started by creating a data model for expenses using a `struct` called `ExpenseItem` with properties like `name`, `type`, and `amount`. I then stored these items in an array using `@State` to manage the list of expenses. Next, I built a form to add new expenses using `TextField`, `Picker`, and `Button`. The form allowed users to input the expense name, select a category (like "Personal" or "Business"), and enter the amount. When the user tapped the "Add" button, the new expense was appended to the list using `append()`. I displayed the list of expenses using a `List` view, with each row showing the expense name, type, and amount. To make the UI more dynamic, I added a `NavigationView` and a `NavigationLink` to show a detail view when an expense was tapped. By the end of the day, I had a fully functional expense tracker app that could add, display, and manage expenses, and I’m excited to expand it with features like editing and deleting items!  


### Day 39: Building a Custom Video Player  

Today, I worked on building a **custom video player** in SwiftUI using `AVKit`. Following the Day 39 material], I started by importing the `AVKit` framework and creating an `AVPlayer` to handle video playback. I used `VideoPlayer` from SwiftUI to display the video on the screen, which made it easy to integrate video content into the app. Next, I added custom controls like a play/pause button, a slider for seeking, and a label to display the current time and duration. I used `@State` to manage the player’s state, such as whether it was playing or paused, and updated the UI dynamically based on these changes.  I also experimented with loading videos from both local resources and remote URLs. For remote videos, I used `URLSession` to fetch the video file and passed the URL to `AVPlayer`. By the end of the day, I had a fully functional custom video player with interactive controls, and I’m excited to use this in apps that require video playback, like tutorials or media players!  


### Day 38: Building a Settings Screen with UserDefaults  

Today, I worked on creating a **settings screen** that saves user preferences using `UserDefaults`. Following the day material, I started by designing a simple form with a `Toggle` for enabling notifications, a `TextField` for the user’s name, and a `Picker` for selecting a theme.  I used `UserDefaults` to save and retrieve these preferences. For example, I saved the state of the `Toggle` using `UserDefaults.standard.set(_:forKey:)` and retrieved it using `UserDefaults.standard.bool(forKey:)`. Similarly, I saved the user’s name and selected theme using `UserDefaults.standard.string(forKey:)` and `UserDefaults.standard.integer(forKey:)`. To make the app more dynamic, I used `@AppStorage` to bind the `Toggle`, `TextField`, and `Picker` directly to `UserDefaults`. This automatically saved and updated the preferences without needing extra code. By the end of the day, I had a fully functional settings screen that persisted user preferences across app launches, and I’m excited to use this in apps that require customizable user experiences!  


### Day 37: Working with FileManager and File System  

Today, I explored how to interact with the **file system** in SwiftUI using `FileManager`. Following the day material, I started by creating a simple app that lets users save and load text files. I used `FileManager` to get the app’s document directory path using `FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)`.  

Next, I created a function to save a text file to the document directory. This involved converting the text to `Data` using `String.write(to:atomically:encoding:)` and writing it to a file at the specified path. I also built a function to load the text file back into the app by reading the file’s contents using `String(contentsOf:encoding:)`.  To make the app more interactive, I added a `TextField` for user input and buttons to save and load the text. I also displayed a list of saved files in the document directory using `FileManager.default.contentsOfDirectory(atPath:)`. By the end of the day, I had a fully functional app that could save, load, and manage text files, and I’m excited to use these skills in apps that require local file storage!  

### Day 36: Building a Custom Video Player  

Today, I worked on building a **custom video player** in SwiftUI using the `AVKit` framework. Following the material, I started by importing `AVKit` and creating a `VideoPlayer` view. I used `AVPlayer` to load a video file from the app’s bundle, and it felt like magic to see the video play on the screen!  Next, I added custom controls to the video player, such as a play/pause button and a slider to scrub through the video. I used `@State` to track the video’s playback status and `Timer` to update the slider’s position as the video played. I also added a full-screen toggle button using `presentationMode` to expand the video player to full screen.  One thing I learned was how to handle video playback events, like pausing when the view disappears or looping the video when it ends. By the end of the day, I had a fully functional custom video player and I’m excited to use this in projects like media players or tutorials!  


### Day 35: Building a Searchable List  

Today, I worked on creating a **searchable list** in SwiftUI, which allows users to filter items dynamically. Following the material, I started by creating a list of items, such as a list of fruits, using a `@State` variable to store the data. I then added a `TextField` at the top of the list to act as a search bar. Using the `.searchable()` modifier, I made the list searchable and connected it to a `@State` variable called `searchText`. As the user typed in the search bar, I filtered the list of items using the `filter()` method, comparing each item to the `searchText`. For example, I filtered the fruits list to only show items that contained the search text.  

I also added a `debounce` effect using Combine’s `Debounce` publisher to delay the filtering until the user stopped typing, which improved performance and made the search feel smoother. By the end of the day, I had a fully functional searchable list that dynamically updated as the user typed! 



### Day 34: Working with ScrollView and Lazy Stacks  

Today, I explored how to use **ScrollView** and **Lazy Stacks** to build efficient and dynamic layouts. Following the Day Material, I started by creating a vertical `ScrollView` with a `VStack` inside to display a list of items. I added 100 `Text` views to the `VStack` and noticed that all views were rendered immediately, even if they weren’t visible on the screen. To improve performance, I replaced the `VStack` with a `LazyVStack`, which only renders views as they become visible. This made the app much faster and more efficient, especially with large datasets. I also experimented with `LazyHStack` to create a horizontal scrolling list, which worked perfectly for a photo gallery or carousel layout.  One thing I learned was how to use the `ScrollViewReader` to programmatically scroll to a specific item in the list. For example, I added a button that scrolled to the 50th item using `scrollTo(id:anchor:)`. By the end of the day, I had a solid understanding of how to use `ScrollView` and `Lazy Stacks` to build efficient and dynamic UIs, and I’m excited to apply these techniques in more complex projects!  



### Day 33: Building a Custom Tab Bar  

Today, I focused on creating a **custom tab bar** in SwiftUI to replace the default `TabView`. I started by designing a bottom bar with icons and labels for each tab. Using `HStack`, I arranged the tabs horizontally and added a `@State` variable called `selectedTab` to track the currently selected tab.  For the active tab, I added a custom indicator, like a small underline, using a `Rectangle` view with a fixed height and width. I used a conditional statement to change the color of the icon and text for the selected tab, making it visually distinct. To handle tab switching, I added a `Button` to each tab item that updated the `selectedTab` state. I also added a smooth transition between tabs by wrapping the tab content in a `Group` and using `.animation(.easeInOut)` to animate the changes. By the end of the day, I had a fully functional custom tab bar that looked sleek and worked seamlessly. 

### Day 32: Working with Notifications  

Today, I explored how to schedule and handle **local notifications** in SwiftUI. Following the day material, I started by requesting permission to send notifications using `UNUserNotificationCenter`. This involved calling `requestAuthorization(options:)` and handling the user’s response. Once permission was granted, I created a simple notification with a title, body, and sound.   Using `UNNotificationRequest`, I scheduled the notification to trigger after a specific time interval, like 5 seconds. It was satisfying to see the notification pop up on the screen exactly when expected! I also experimented with custom actions by adding buttons to the notification, such as "Snooze" and "Dismiss," and handling the user’s response in the app delegate. One thing I learned was how to handle notification taps by checking the `scene(_:openURLContexts:)` method in the `SceneDelegate`. By the end of the day, I had a solid understanding of how to integrate notifications into a SwiftUI app!

### Day 31: Building a Weather App  

Today, I decided to build a **weather app** to practice working with APIs and displaying real-time data. Following the Day 31 material, I started by fetching weather data from a public API using `URLSession`. It was exciting to see raw JSON data transform into a structured Swift object using the `Codable` protocol. I created a simple UI to display the weather information, including the temperature, weather condition, and an icon. Using `AsyncImage`, I loaded weather icons directly from the API, and it felt like magic to see them appear on the screen. I also added a `Refresh` button to fetch the latest data, which made the app feel more dynamic.  


### Day 30: Exploring Advanced Animations  

Today, I took my animations to the next level! I explored more advanced animation techniques in SwiftUI. I started by creating a `Spring` animation for a bouncing ball, adjusting the damping and response to make it feel more natural. It was fun to tweak the values and see how the ball’s movement changed.  Next, I experimented with `AnimatableModifier` to create custom animations. I built a progress bar that animated its width and color based on a progress value. Watching the bar grow and change color smoothly was incredibly satisfying. I also tried combining multiple animations, like rotating and scaling a view at the same time, which added a lot of polish to the UI.  


### Day 29: Building a Simple Drawing App  

Today, I got creative and built a **simple drawing app** in SwiftUI! I started by setting up a canvas where users could draw with their fingers. Using a `Path` and `Gesture` recognizers, I tracked the user’s touch movements and drew lines on the screen. It was fascinating to see the lines appear in real-time as I moved my finger around. Next, I added some customization options, like changing the line color and thickness. I used a `ColorPicker` and a `Slider` to let users adjust these settings, and it was satisfying to see the drawing update dynamically. I also added a "Clear" button to reset the canvas, which made the app feel more complete. One thing I realized is how powerful SwiftUI’s gesture system is for creating interactive experiences. By the end of the day, I had a fully functional drawing app, and it reminded me how fun it is to build something that lets users express their creativity. 

### Day 28: Playing with Sounds and Haptics  

Today, I decided to make my app a little more lively by adding **sounds** and **haptics**! Following the Day 28 material, I started by playing a sound effect when a button was tapped. Using the `AVFoundation` framework, I loaded a short "ding" sound and played it with `AVAudioPlayer`. It was surprisingly easy, and the sound made the app feel more interactive and fun. Next, I explored **haptics**—those little vibrations that make your phone feel alive. I used `UINotificationFeedbackGenerator` to create a success vibration when a task was completed, and `UIImpactFeedbackGenerator` for a subtle tap when a button was pressed. It was amazing how such small details could make the app feel so much more polished. One thing I realized is how sounds and haptics can enhance the user experience, making interactions feel more tangible and satisfying. By the end of the day, my app was buzzing and beeping like a little robot, and I couldn’t stop tapping buttons just to feel the vibrations!

### Day 27: Building a Custom Camera View  

I tackled something really exciting—building a **custom camera view** in SwiftUI! Following the the material I started by integrating the `AVFoundation` framework to access the device’s camera. I created a `UIViewControllerRepresentable` to bridge UIKit’s `AVCaptureSession` with SwiftUI, which felt like a great way to combine the power of both frameworks. Once the camera was set up, I added a shutter button to capture photos. It was thrilling to see the camera preview on the screen and snap a photo with just a tap! I also explored saving the captured photo to the user’s photo library using `UIImageWriteToSavedPhotosAlbum`, which worked seamlessly. One challenge was handling permissions for camera access, but using `AVCaptureDevice.requestAccess(for:)` made it manageable. By the end of the day, I had a fully functional camera app, and it reminded me how versatile SwiftUI can be when combined with UIKit.  


### Day 26: Working with Maps and Location Data  

Today, I explored how to integrate **maps** and **location data**. Following the [Day 26 material](https://www.hackingwithswift.com/100/swiftui/26), I started by adding a `Map` view to display a map on the screen. Using the `MapKit` framework, I was able to show a specific location by setting its coordinates. It felt like magic to see the map zoom in on a place I chose!   Next, I added annotations to the map to mark points of interest. I created a custom annotation view with a pin and a label, and it was satisfying to see them appear on the map. I also experimented with user interaction, like tapping an annotation to show more details. One thing I learned was how to request location permissions and display the user’s current location on the map. This involved using `CLLocationManager` and handling authorization status, which was a bit tricky but rewarding once it worked. In final, I felt confident using maps and location data in SwiftUI! 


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



