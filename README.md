import java.util.Scanner;

public class ShoppingSystem {

    static Scanner sc = new Scanner(System.in);

    // User details
    static String username = "";
    static String password = "";
    static boolean registered = false;
    static boolean loggedIn = false;

    // Product details
    static int[] productIds = {101, 102, 103};

    static String[] productNames = {
        "Wireless Mouse",
        "Mechanical Keyboard",
        "USB-C Hub"
    };

    static int[] prices = {1000, 2500, 1500};

    // Shopping cart
    static int[] cart = new int[3];

    // MAIN METHOD
    public static void main(String[] args) {

        int choice;

        System.out.println("================================");
        System.out.println("     ONLINE SHOPPING SYSTEM");
        System.out.println("================================");

        do {
            System.out.println("1. Register");
            System.out.println("2. Login");
            System.out.println("3. View Products");
            System.out.println("4. Add to Cart");
            System.out.println("5. View Cart");
            System.out.println("6. Checkout");
            System.out.println("7. Exit");

            choice = readInt("Enter choice: ");

            switch (choice) {

                case 1:
                    register();
                    break;

                case 2:
                    login();
                    break;

                case 3:
                    viewProducts();
                    break;

                case 4:
                    addToCart();
                    break;

                case 5:
                    viewCart();
                    break;

                case 6:
                    checkout();
                    break;

                case 7:
                    System.out.println("\nThank you for shopping!");
                    System.out.println("Visit Again!");
                    break;

                default:
                    System.out.println("Invalid Choice! Try Again.");
            }

        } while (choice != 7);

        sc.close();
    }

    // INPUT VALIDATION
    static int readInt(String message) {
        while (true) {
            System.out.print(message);

            try {
                return Integer.parseInt(sc.nextLine().trim());
            } catch (NumberFormatException e) {
                System.out.println("Please enter a valid number!");
            }
        }
    }

    // REGISTER
    static void register() {

        if (registered) {
            System.out.println("User Already Registered!");
            return;
        }

        System.out.println("\n======= REGISTRATION =======");

        System.out.print("Enter Username: ");
        username = sc.nextLine().trim();

        if (username.isEmpty()) {
            System.out.println("Username cannot be empty!");
            return;
        }

        System.out.print("Enter Password: ");
        password = sc.nextLine();

        if (password.isEmpty()) {
            System.out.println("Password cannot be empty!");
            username = "";
            return;
        }

        registered = true;

        System.out.println("\nRegistration Successful!");
    }

    // LOGIN
    static void login() {

        if (!registered) {
            System.out.println("Please Register First!");
            return;
        }

        if (loggedIn) {
            System.out.println("Already Logged In!");
            return;
        }

        System.out.println("\n======= LOGIN =======");

        System.out.print("Enter Username: ");
        String user = sc.nextLine().trim();

        System.out.print("Enter Password: ");
        String pass = sc.nextLine();

        if (username.equals(user) && password.equals(pass)) {

            loggedIn = true;
            System.out.println("\nLogin Successful!");

        } else {
            System.out.println("\nInvalid Username or Password!");
        }
    }

    // VIEW PRODUCTS
    static void viewProducts() {

        System.out.println("\n======= AVAILABLE PRODUCTS =======");

        System.out.printf("%-12s %-25s %s%n",
                "Product ID", "Product Name", "Price");

        for (int i = 0; i < productIds.length; i++) {

            System.out.printf("%-12d %-25s Rs. %d%n",
                    productIds[i], productNames[i], prices[i]);
        }
    }

    // ADD TO CART
    static void addToCart() {

        if (!loggedIn) {
            System.out.println("Please Login First!");
            return;
        }

        viewProducts();

        int id = readInt("\nEnter Product ID: ");
        int quantity = readInt("Enter Quantity: ");

        if (quantity <= 0) {
            System.out.println("Quantity must be greater than zero!");
            return;
        }

        for (int i = 0; i < productIds.length; i++) {

            if (productIds[i] == id) {

                cart[i] += quantity;

                System.out.println("\nProduct Added to Cart!");

                System.out.println("Total Amount: Rs. "
                        + (prices[i] * quantity));

                return;
            }
        }

        System.out.println("Invalid Product ID!");
    }

    // VIEW CART
    static void viewCart() {

        if (!loggedIn) {
            System.out.println("Please Login First!");
            return;
        }

        System.out.println("\n======= YOUR SHOPPING CART =======");

        int grandTotal = 0;
        boolean empty = true;

        System.out.printf("%-12s %-25s %-10s %-10s%n",
                "Product ID", "Product Name", "Quantity", "Total");

        for (int i = 0; i < cart.length; i++) {

            if (cart[i] > 0) {

                empty = false;

                int total = prices[i] * cart[i];
                grandTotal += total;

                System.out.printf("%-12d %-25s %-10d Rs. %d%n",
                        productIds[i],
                        productNames[i],
                        cart[i],
                        total);
            }
        }

        if (empty) {
            System.out.println("Your Cart is Empty!");
            return;
        }

        System.out.println("-----------------------------------");
        System.out.println("Grand Total: Rs. " + grandTotal);
    }

    // CHECKOUT
    static void checkout() {

        if (!loggedIn) {
            System.out.println("Please Login First!");
            return;
        }

        int grandTotal = 0;

        for (int i = 0; i < cart.length; i++) {
            grandTotal += prices[i] * cart[i];
        }

        if (grandTotal == 0) {
            System.out.println("Your Cart is Empty!");
            return;
        }

        System.out.println("\n======= CHECKOUT =======");

        viewCart();

        System.out.println("\nTotal Amount: Rs. " + grandTotal);

        System.out.println("Order Placed Successfully!");

        System.out.println("Thank You for Shopping!");

        // Clear cart after successful checkout
        for (int i = 0; i < cart.length; i++) {
            cart[i] = 0;
        }
    }
}

