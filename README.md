import java.util.Scanner;
class GymArea {
    String name = "Gym";
    int peopleCount = 0;
    boolean light1 = false;
    boolean light2 = false;
    boolean light3 = false; }
class SwimmingArea {
    String name = "Swimming";
    int peopleCount = 0;
    boolean light1 = false;
    boolean light2 = false;
    boolean light3 = false; }

public class AccommodationManager {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        GymArea gym = new GymArea();
        SwimmingArea pool = new SwimmingArea();
        String currentArea = "Gym";
        GymArea activeGym = gym;
        SwimmingArea activePool = pool;
        System.out.println("Welcome to Accommodation Area Manager!");
        boolean keepRunning = true;        
        while (keepRunning) {
            System.out.println("\n Main Menu");
            System.out.println("S - Select active area (G - Gym, P - Swimming)");
            System.out.println("W - Prompt for an integer n and add n occupants to the active area");
            System.out.println("X - Prompt for an integer n and remove n occupants; the count must not go below zero");
            System.out.println("Y - Prompt for a light number (1-3) and switch ON that light in the active area (accept only 1, 2, or 3)");
            System.out.println("Z - Prompt for a light number (1-3) and switch OFF that light in the active area");
            System.out.println("R - Report status (area name, occupants, light states)");
            System.out.println("Q - Quit the program");
            System.out.print("What would you like to do? ");
            
            String choice = input.nextLine().toUpperCase();
            if (choice.equals("S")) {
                System.out.print("Choose area (G for Gym, P for Swimming): ");
                String areaChoice = input.nextLine().toUpperCase();
                
                if (areaChoice.equals("G")) {
                    currentArea = "Gym";
                    System.out.println("Gym is now the active area");
                } else if (areaChoice.equals("P")) {
                    currentArea = "Swimming";
                    System.out.println("Swimming is now the active area");
                } else {
                    System.out.println("Sorry, that's not a valid choice. Please enter G or P.");
                }
            } else if (choice.equals("W")) {
                System.out.print("How many people do you want to add? ");
                try {
                    int number = Integer.parseInt(input.nextLine());
                    if (number < 0) {
                        System.out.println("Please enter a positive number");
                    } else {
                        if (currentArea.equals("Gym")) {
                            gym.peopleCount += number;
                        } else {
                            pool.peopleCount += number;
                        }
                        System.out.println(number + " people added to " + currentArea + " area");
                    }
                } catch (Exception e) {
                    System.out.println("That's not a valid number! Please enter integers only.");
                }
                
            } else if (choice.equals("X")) {
                
                System.out.print("How many people do you want to remove? ");
                try {
                    int number = Integer.parseInt(input.nextLine());
                    if (number < 0) {
                        System.out.println("Please enter a positive number");
                    } else {
                        if (currentArea.equals("Gym")) {
                            gym.peopleCount = Math.max(0, gym.peopleCount - number);
                        } else {
                            pool.peopleCount = Math.max(0, pool.peopleCount - number);
                        }
                        System.out.println(number + " people removed from " + currentArea + " area");
                    }
                } catch (Exception e) {
                    System.out.println("That's not a valid number! Please enter integers only.");
                }
            } else if (choice.equals("Y")) {
              
                System.out.print("Which light do you want to turn ON? (1, 2, or 3): ");
                String lightChoice = input.nextLine();
                
                if (lightChoice.equals("1") || lightChoice.equals("2") || lightChoice.equals("3")) {
                    int lightNum = Integer.parseInt(lightChoice);   
                    if (currentArea.equals("Gym")) {
                        if (lightNum == 1) gym.light1 = true;
                        if (lightNum == 2) gym.light2 = true;
                        if (lightNum == 3) gym.light3 = true;
                    } else {
                        if (lightNum == 1) pool.light1 = true;
                        if (lightNum == 2) pool.light2 = true;
                        if (lightNum == 3) pool.light3 = true;
                    }
                    System.out.println("Light " + lightNum + " turned ON in " + currentArea + " area");
                } else {
                    System.out.println("Invalid light number! Please enter only 1, 2, or 3.");
                }
                
            } else if (choice.equals("Z")) {
    
                System.out.print("Which light do you want to turn OFF? (1, 2, or 3): ");
                String lightChoice = input.nextLine();
                
                if (lightChoice.equals("1") || lightChoice.equals("2") || lightChoice.equals("3")) {
                    int lightNum = Integer.parseInt(lightChoice);
                    
                    if (currentArea.equals("Gym")) {
                        if (lightNum == 1) gym.light1 = false;
                        if (lightNum == 2) gym.light2 = false;
                        if (lightNum == 3) gym.light3 = false;
                    } else {
                        if (lightNum == 1) pool.light1 = false;
                        if (lightNum == 2) pool.light2 = false;
                        if (lightNum == 3) pool.light3 = false;
                    }
                    System.out.println("Light " + lightNum + " turned OFF in " + currentArea + " area");
                } else {
                    System.out.println("Invalid light number! Please enter only 1, 2, or 3.");
                }
            } else if (choice.equals("R")) {
                System.out.println("\n=== Status Report ===");
                System.out.println("Active Area: " + currentArea);
                if (currentArea.equals("Gym")) {
                    System.out.println("Occupants: " + gym.peopleCount);
                    System.out.println("Light 1: " + (gym.light1 ? "ON" : "OFF"));
                    System.out.println("Light 2: " + (gym.light2 ? "ON" : "OFF"));
                    System.out.println("Light 3: " + (gym.light3 ? "ON" : "OFF"));
                } else {
                    System.out.println("Occupants: " + pool.peopleCount);
                    System.out.println("Light 1: " + (pool.light1 ? "ON" : "OFF"));
                    System.out.println("Light 2: " + (pool.light2 ? "ON" : "OFF"));
                    System.out.println("Light 3: " + (pool.light3 ? "ON" : "OFF"));
                }
                System.out.println("    \n");
                
            } else if (choice.equals("Q")) {
                
                keepRunning = false;
                System.out.println("Thank you for using the system. Goodbye!");
                
            } else {
                System.out.println("That's not a valid option. Please choose S, W, X, Y, Z, R, or Q.");
            }
        }
        
        input.close();
    }
}
