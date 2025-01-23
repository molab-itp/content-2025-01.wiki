1/23

Today I'm trying to finish my assignment for part2 so I've been researching about variables, for-loops and functions related to it. The examples in the list of assignments have inspired me and I have spent a long time looking at how the code works. The process of writing the code is not very difficult, but I don't know how to run this code in GitHub, I have been researching for a long time and I still can't. So I've posted the code below.

import UIKit

var greeting = "Hello, playground"

import Foundation

let pattern = "✨🩰🎀🌙"

func getCharacter ( from str: String, at index: Int) -> String {
    let charIndex = str.index(str.startIndex, offsetBy: index)
    return String(str[charIndex])
}

func createLine (length: Int)-> String{
    var line = ""
    for _ in 0..<length{
        let randomIndex = Int.random(in: 0..<pattern.count)
        line += getCharacter(from:pattern, at: randomIndex)
    }
    return line
}

func createBlock(rows: Int, columns: Int){
    for _ in 0..<rows{
        print(createLine(length: columns))
    }
}

createBlock(rows: 6, columns: 10)



The difficulties I encountered in the process:

From time to time I didn't notice the need for spaces or typing errors followed by code that couldn't be defined.
It took me a long time to find out which word I had mistyped.
And storing it on GitHub is a very complicated thing that I still don't understand. 😭

Time I spent today: 4h
