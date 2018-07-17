## Example Spiral Iterator 

```swift
struct SpiralIterator: IteratorProtocol {
    typealias ElementType = (x: UInt, y: UInt)
    typealias Element = Int
    
    let n: UInt
    let matrix: [[Int]]
    var pos: (x: UInt, y: UInt) = (0, 0)
    var side = (top: false, right: false, bottom: false, left: false)
    var it: UInt = 0
    var count: UInt = 0
    
    
    init(matrix: [[Int]]) {
        self.matrix = matrix
        self.n = UInt(bitPattern: self.matrix.count)
        self.pos = (n - 1, 0)
    }
    
    public mutating func next() -> SpiralIterator.Element? {
        
        if n == 0 { return nil }
        if n == 1 { return getElem(at: pos) }
        if count == n * n { return nil }
        
        let nextValue = pos
        
        if side.top && side.left && side.right && side.left {
            side = (false, false, false, false)
            pos = (n - it - 1, it + 1)
            it = it + 1
        }
        
        if !side.top {
            pos = (pos.x - 1, pos.y)
            side.top = pos.x == it
        } else if !side.left {
            pos = (pos.x, pos.y + 1)
            side.left = pos.y == n - it - 1
        } else if !side.bottom {
            pos = (pos.x + 1, pos.y)
            side.bottom = pos.x == n - it - 1
        } else if !side.right {
            pos = (pos.x, pos.y - 1)
            side.right = pos.y == it + 1
        }
        
        count = count + 1
        
        return getElem(at: nextValue)
    }
    
    func getElem(at: ElementType) -> Int? {
        let x = Int(bitPattern: at.x), y = Int(bitPattern: at.y)
        return self.matrix[y][x]
    }
    
}

struct SpiralSequence: Sequence {
    
    let matrix: [[Int]]
    
    init(matrix: [[Int]]) {
        self.matrix = matrix
    }
    
    func makeIterator() -> SpiralIterator {
        return SpiralIterator(matrix: self.matrix)
    }
}
//let ma: [[Int]] = [[21, 22, 23, 24, 25], [20, 7 ,8 ,9 ,10], [19, 6, 1, 2, 11], [18, 5, 4, 3, 2, 12], [17, 16, 15, 14, 13]]
//[25, 24, 23, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

//let ma: [[Int]] = [[13, 14, 15, 16], [12, 3, 4, 5], [11, 2, 1, 6], [10, 9, 8, 7]]
//[16, 15, 14, 13, 12, 11, 10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

//let ma: [[Int]] = [[7, 8, 9], [6, 1, 2], [5, 4, 3]]
//[9, 8, 7, 6, 5, 4, 3, 2, 1]

let ma: [[Int]] = [[7, 8, 9], [6, 1, 2], [5, 4, 3]]
let sq = SpiralSequence(matrix: ma) // [5, 6, 7, 8, 9, 2, 3, 4, 6]

Array(sq)
```