
class Person {
	// stored properties
	var firstName : String 
	var lastName : String
	
	// computed Properies
	var fullName : String {
		get{
			return firstName + " " + lastName
			
		}
	//	set {
	//	firstName = newValue
	//	} 
		
		set (newName) {
			firstName = newName
		}
		
	}
	
	//"init" need for class and no need for struck of paramiter value
	init(first : String, last: String) {
		self.firstName = first 
		self.lastName = last
	} 
}

var examplePerson = Person(first : "Azmal", last : "Hossain") 
print(examplePerson.fullName)

examplePerson.fullName = "Mohd belal bin"

print(examplePerson.fullName)