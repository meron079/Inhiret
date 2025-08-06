class Vehicle {
    String brandName;
    double rentalPricePerDay;

    public Vehicle(String brandName, double rentalPricePerDay) {
        this.brandName = brandName;
        this.rentalPricePerDay = rentalPricePerDay;
    }

    public void displayDetails() {
        System.out.println("Brand Name: " + brandName);
        System.out.println("Rental Price per Day: $" + rentalPricePerDay);
    }
}

class Car extends Vehicle {
    int numberOfSeats;

    public Car(String brandName, double rentalPricePerDay, int numberOfSeats) {
        super(brandName, rentalPricePerDay); // Call the parent class's constructor
        this.numberOfSeats = numberOfSeats;
    }

    @Override
    public void displayDetails() {
        super.displayDetails();
        System.out.println("Number of Seats: " + numberOfSeats);
    }
}

class Motorcycle extends Vehicle {
    String handlebarType;

    
    public Motorcycle(String brandName, double rentalPricePerDay, String handlebarType) {
        super(brandName, rentalPricePerDay); 
        this.handlebarType = handlebarType;
    }

    @Override
    public void displayDetails() {
        super.displayDetails();
        System.out.println("Handlebar Type: " + handlebarType);
    }
}

public class Main {
    public static void main(String[] args) {
        // Create a Car object
        Car car = new Car("Toyota", 50.0, 5);
        System.out.println("Car Details:");
        car.displayDetails();
        System.out.println();

        Motorcycle motorcycle = new Motorcycle("Yamaha", 30.0, "Sport");
        System.out.println("Motorcycle Details:");
        motorcycle.displayDetails();
    }
}
