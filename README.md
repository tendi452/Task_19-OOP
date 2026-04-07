# Task_19-OOP
inheritance
# inheritance is when we use a previous/parent class to help us assign new attributes to a new class(child class), old attributes are compared to new attributes in the new class by making use of arguments in the form of Boleans(True/False). 

Class car :
          
          is_running = False

          def __innit__(self.make.model)
          self.make = make
          self.model = model

        def.start_car.car(self) :
        self.is_running = true 
# our parent class has been created 
# for our child class, we need an argument using a Bolean (True/False arguments)

    def turn_off_car(self) :  
    self.is_running = False 

    def show_make_and_model(self) :
        print( f "This car is a {self.model}, {self.model}")

Class PickUpTruck(Car) :

     is load = False

  def load(self) :
     self.is_loaded = True

  def unload(self) = False
     self.is_loaded = False

  pickup_truck_1 = PickupTruck("Toyota", "Hilux")
  pickup_truck_1.load()
  
  print(pickup_truck_1.is.running)
  print(pickup_truck.is.loaded)
   
  pickup_truck_1.show.make_and_model()
  # should this code run, according to our commands, what we would get from our class from our code would be True for our first argument and True for our second argument and lastly the statement for our command would read "this car is a Toyota Hilux".
 
