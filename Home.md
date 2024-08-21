Welcome to the Polimorfismo-Ejemplo wiki!

class Animal:
    def __init__(self, name):
        self.name = name

    def make_sound(self):
        raise NotImplementedError("Subclass must implement abstract method")


class Dog(Animal):
    def make_sound(self):
        return f"{self.name} dice: Woof!"


class Cat(Animal):
    def make_sound(self):
        return f"{self.name} dice: Meow!"


class Cow(Animal):
    def make_sound(self):
        return f"{self.name} dice: Moo!"


def animal_sound(animal: Animal):
    print(animal.make_sound())


dog = Dog("Rex")
cat = Cat("Whiskers")
cow = Cow("Bessie")


animal_sound(dog)  
animal_sound(cat)  
animal_sound(cow) 
