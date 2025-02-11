### Week 03 Homework Links 

Project Link: [Click Here](https://github.com/yaakulya123/molab-2025-01-Yaakulya/tree/main/Week3/SlashDesign_Week3/SlashDesign_Week3)

- I spent most of my time learning how the `Canvas` view works and how to draw random diagonal lines using `Path`. At first, I tried using `Rectangle()` instead of `Path`, but it didn’t work because `Rectangle()` doesn’t allow drawing diagonal lines. I fixed this by using `Path.move(to:)` and `Path.addLine(to:)` to create slashes.

- Initially, the pattern kept clearing and restarting, which wasn’t what I wanted. I struggled to find a way to stop drawing once the grid was full. After testing different conditions, I fixed it by adding a `currentIndex` variable that tracks the number of drawn elements. When it reaches the grid limit, I stop adding new lines.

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


