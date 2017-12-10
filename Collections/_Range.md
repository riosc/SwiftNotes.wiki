# Content
* [1. Ranges](#ranges)
* [2. Range Types](#range_types)
  * [2.1 Range](#range)
  * [2.2 ClosedRange](#closedrange)
  * [2.3 CountableRange](#countablerange)

## <a name="ranges"></a>1. Ranges
Is an interval of values, defined by its lower and upper bounds. 

* There **eight distint** concrete types that represents ranges, and each type capture different constraints on the value. The two most essencial types are: `Range` and `ClosedRange`. Both have a generic `Bound` parameter. It must be `Comparable`.
*  We **can't iterate** over `Range` and `ClosedRange`.
*  Only half open range can represent and **empty value**. Ex: `10..<10`
*  Only closed range can contain the maximun value its element type can represent. Ex `Int.min...Int.max`.

## <a name="range_types"></a>2. Range Types
### <a name="range"></a>2.1 Range: Half open range `(..<)`

```Swift
// half open range, 10 is not included
let digits = 0..<10
print(digits) // 0..<10
```

### <a name="closedrange"></a> 2.2 ClosedRange: `(...)`

```swift
// closed ranges, "z" is included
let letters = Character("a")...Character("z")
print(letters) // a...z  		
```
### <a name="countablerange"></a>2.3 CountableRange
  A `CountableRange` is a range with the additional constraint that its element type conforms to `Strideable` (with integer steps). Swift calls these capable ranges *countable* because they only can be iterated over.

```swift  
	// ===========================================================================//
	// Example 1: Custom range with enums
	// ===========================================================================//
	
	enum GameDificulty: Int {
	    case level1, level2, level3, level4, level5
	}
	
	extension GameDificulty: Comparable {
	    
	    public static func ==(lhs: GameDificulty, rhs: GameDificulty) -> Bool {
	        return lhs.rawValue == rhs.rawValue
	    }
	    
	    public static func <(lhs: GameDificulty, rhs: GameDificulty) -> Bool {
	        return lhs.rawValue < rhs.rawValue
	    }
	    
	    public static func <=(lhs: GameDificulty, rhs: GameDificulty) -> Bool {
	        return lhs.rawValue <= rhs.rawValue
	    }
	
	    public static func >=(lhs: GameDificulty, rhs: GameDificulty) -> Bool {
	        return lhs.rawValue >= rhs.rawValue
	    }
	    
	    public static func >(lhs: GameDificulty, rhs: GameDificulty) -> Bool {
	        return lhs.rawValue > rhs.rawValue
	    }
	}
	
	extension GameDificulty: Strideable {
	    
	    typealias Stride = Int
	    public func distance(to other: GameDificulty) -> GameDificulty.Stride {
	        return 1
	    }
	    public func advanced(by n: GameDificulty.Stride) -> GameDificulty {
	        return GameDificulty(rawValue: self.rawValue + n)!
	    }
	}
	
	// Custom range type
	let intermediate = GameDificulty.level1...GameDificulty.level3
	print(intermediate)
	
	// Calculeting next item
	let lev3 = GameDificulty.level2.advanced(by: 1)
	
	// Iterating over all elements of `GameDificulty`
	for level in GameDificulty.level1...GameDificulty.level5 {
	    print(level)
}    
```
    
    
```swift
	// ===========================================================================//
	// Example 2: Custom range with option set
	// ===========================================================================//
	
	struct WeekDays: OptionSet, CustomStringConvertible {
	    let rawValue: Int
	
	    static let sunday       = WeekDays(rawValue: 1 << 0)
	    static let monday       = WeekDays(rawValue: 1 << 1)
	    static let tuesday      = WeekDays(rawValue: 1 << 2)
	    static let wednesday    = WeekDays(rawValue: 1 << 3)
	    static let thursday     = WeekDays(rawValue: 1 << 4)
	    static let friday       = WeekDays(rawValue: 1 << 5)
	    static let saturday     = WeekDays(rawValue: 1 << 6)
	    
	    static let bussines:WeekDays = [.monday, .tuesday, .wednesday, .thursday, .friday]
	    static let all: WeekDays = [.bussines, .saturday, .sunday]
	    static let bussinesRange = WeekDays.monday...WeekDays.friday
	    
	    public var description: String {
	        switch self {
	        case .sunday: return "Sunday"
	        case .monday: return "Monday"
	        case .tuesday: return "Tuesday"
	        case .wednesday: return "Wednesday"
	        case .thursday: return "Thursday"
	        case .friday: return "Friday"
	        case .saturday: return "Saturday"
	        default: return "Sunday"
	    	}
		}
	    
	}
	
	extension WeekDays: Comparable {
	
	    public static func ==(lhs: WeekDays, rhs: WeekDays) -> Bool {
	        return lhs.rawValue == rhs.rawValue
	    }
	    
	    public static func <(lhs: WeekDays, rhs: WeekDays) -> Bool {
	        return lhs.rawValue < rhs.rawValue
	    }
	    
	    public static func <=(lhs: WeekDays, rhs: WeekDays) -> Bool {
	        return lhs.rawValue <= rhs.rawValue
	    }
	    
	    public static func >=(lhs: WeekDays, rhs: WeekDays) -> Bool {
	        return lhs.rawValue >= rhs.rawValue
	    }
	    
	    public static func >(lhs: WeekDays, rhs: WeekDays) -> Bool {
	        return lhs.rawValue > rhs.rawValue
	    }
	}
	
	extension WeekDays: Strideable {
	    typealias Stride = Int
	    public func distance(to other: WeekDays) -> WeekDays.Stride {
	        return 1
	    }
	    public func advanced(by n: WeekDays.Stride) -> WeekDays {
	        return WeekDays(rawValue: self.rawValue << n)
	    }
	}
	
	for day in WeekDays.bussinesRange {
	    print(day)
	}

```    

