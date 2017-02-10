let myObtion : Int? = 20
if let myVariable = myObtion where myObtion < 25{
 print("the final variable got \(myVariable)")
}

let myMovie = "usa makes a lot of movie on base of truth history"
switch myMovie {
case "india","bangla","nepali":
 print("them movie is not to reality")
case "malaysia":
 print("mostly movie is about ghost story.")
case let myVariable2 where myVariable2.hasPrefix("usa"):
 print("Hollywood is usa, and \(myVariable2)")
default:
 print("sorry, this is invalid opinion.")
}