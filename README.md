# CCPROG3 Major Course Output #1
GitHub Repository for Major Course Output #1 in CCPROG3 Course from CCS in DLSU from Term 3 AY 2024-2025
- This Program is made by 2 people as a pair requirement for this project
- This Program is Made, Compiled and Run in Visual Studio Code  

**To Compile**: `javac *.java`  
**To Run**: `java JavaJeep`  

<a href= "https://lucid.app/lucidchart/c62a1760-2b3b-4088-a15f-5f7ef016773d/edit?page=5l3mA38qXu4-&invitationId=inv_5460cf21-d470-4085-840b-668d3c5f951e#">UML diagram (Lucidchart)</a>  

## Project Specifications
### Introduction
Starting a coffee business with a truck offers several advantages over a traditional brick-and-mortar store (i.e Starbucks). For one, it provides greater flexibility and lower overhead costs. Additionally, a mobile coffee business can be launched relatively quickly, allowing you to get up and running faster and start serving customers sooner.

For those who may be unfamiliar, a coffee truck is essentially a mobile coffee shop on wheels. It's a vehicle equipped with the necessary equipment to brew and serve high-quality coffee and other beverages. You may have seen similar concepts in action, such as the popular 'Jolli-jeeps' of the 80’s and 90’s in Makati, which are customised jeepneys that serve as mobile food vendors. Inspired by this iconic Filipino concept, our mobile coffee business could be aptly named '**JavaJeeps**' - a playful nod to the Jolli-jeeps, but with a coffee (and OOP) twist. Just like Jolli-jeeps, JavaJeeps would bring customers a unique and exciting experience, serving up great coffee on the go and making it an excellent option for events, festivals, and high-traffic areas."

As a tribute to this innovative business concept, we aim to replicate its success by designing and building a mobile coffee vendor. This will ultimately lead to a **simulated 'Coffee Truck Business'** - a project that showcases our version of a coffee truck. The detailed specifications are as follows:  

#### 1. The Main User Interface

In this simulation application, the user is first presented with the following options until the user chooses to **Exit** the application.

  **1.1. Create a Coffee Truck.**  
  The user can choose to create either a Regular Coffee Truck (JavaJeep) or a Special Coffee Truck (JavaJeep+). Coffee trucks are strategically positioned at different locations across the city. Each truck is assigned to a distinct location, ensuring that no two trucks occupy the same spot.

  These specially constructed vehicles are designed to provide customers with a range of coffee drinks and are equipped with all the necessary provisions, including equipment, ingredients, and other essential supplies.

  Sections 2 & 3 below provide more details about the different types of coffee trucks.

  Part of the creation process is the initial loadout or truck provisioning. The initial loadout process involves assigning items (ingredients or cups) to specific storage bins on the truck, along with their quantities, before deployment. This allows users to customise the truck's configuration for its location. It also involves setting the prices for each product item, including add-on items for Special Trucks.

  **1.2. Simulate Coffee Truck features.**  
  The user can simulate the following features of a specific truck:  

  - Sale and preparation of the coffee drink  

    This feature should include the following:

    - A user interface to effect the sale of a coffee drink according to the parameters discussed in this document.
    - A step-by-step description of the preparation process.
    - Show the breakdown of quantities used (i.e., the number of grams of coffee used)
    - Show the total cost/price of the drink.
    
  - View truck information  

    This feature allows the user to query various information about a specific truck. These include:

    - Coffee Truck Type and Location.
    - The contents of the storage bins, the type of items, and the quantity.
    - The menu (available products) with prices. And for Special trucks, add-ons and extra shots are included.
    - A list of sales transactions– indicating the type of drink, the amount of ingredients used, and the total cost.

  - Restocking of Storage Bins and Maintenance

    The restocking feature lets the user replenish the items in the storage bin. In addition, the user can also:

    - Replace the contents of a storage bin with a different kind of item.
    - Empty a storage bin.

    The maintenance feature lets the user update specific truck information. This includes:

    - The truck location
    - Product price list
    
  **1.3. Dashboard Feature.**  
  The dashboard feature gives the user a bird’s eye view of the status of the Coffee Truck business. At a minimum, the user should be able to see the following information at a glance:
  - The number of coffee trucks deployed. Broken down into truck types
  - The aggregate amount of inventory (ingredients and cups) stored in the trucks. Broken down by the kind of inventory.
  - The combined transaction summary of all trucks. Indicating the type of sale and the aggregate sales total.

  **1.4. Exit**  
  Terminate the application properly. No data will be retained upon exit.

#### 2. Regular Coffee Truck

**2.1. Storage Bins**  
A coffee truck features built-in **Storage Bins** for coffee drink ingredients, including coffee beans, milk, and water.
- A standard truck has eight (8) storage bins to store ingredients and coffee cups.
- Each bin is numbered accordingly for proper identification.
- You can store any item or ingredient in a storage bin, but it must be a single type - you can only store one (1) type of item at a time.
- The table below lists the bin capacity based on the item.

| Item         | Storage Bin Capacity       | 
|:-------------|:---------------------------|
| Small Cup    | 80 pcs                     | 
| Medium Cup   | 64 pcs                     | 
| Large Cup    | 40 pcs                     | 
| Coffee Beans | 1008 grams                 | 
| Milk         | 640 fluid ounces (fl. oz.) | 
| Water        | 640 fluid ounces (fl. oz.) | 

**2.2. The Coffee Drinks**  
Detailed below are the parameters for preparing our coffee drinks.  

- All coffee drinks are available in three (3) sizes
  - Small cup - 8 fluid ounces (fl. oz. )
  - Medium cup - 12 fluid ounces (fl. oz.)
  - Large cup - 16 fluid ounces (fl. oz.)

- We craft every coffee drink using just three (3) essential ingredients.
  - Coffee Bean - measured in grams (g).
  - Milk - measured in fluid ounces (fl. oz).
  - Water - measured in fluid ounces (fl. oz).  
    **Note:** For our purposes, we assume that **one (1) fl. oz. = 28.34952 grams**

- Coffee Drink Preparation
  - We use Espresso brew as the base ingredient for all our coffee drinks. Where a single shot of espresso brew is one (1) fluid ounce, and the Standard brew ratio is 1:18 ( 1 part coffee to 18 parts water )

  - Café Americano ( proportion to cup size).  
    - One (1) part espresso, two (2) parts water
  - Latte (proportion to cup size) 
    - One-fifth (⅕) part espresso and four-fifths (⅘) part Milk.
  - Cappuccino 
    - One-third (⅓) part espresso and two-thirds (⅔) part Milk.

Consider a customer ordering a Medium Cup of Cappuccino. As the barista prepares the order, the simulation will display a step-by-step process, such as:  

| >>> Preparing Medium Cup… <br> >>> Brewing Standard espresso - 1.49 grams of coffee… <br> >>> Adding Milk… <br> >>> Cappuccino Done! |
|:------------------------------|

Important Note: When ingredients and materials are used to prepare a drink, they are automatically deducted from their respective storage bins. This ensures that the storage bin quantities always accurately reflect the current inventory levels in real time.

#### 3. Special Coffee Truck

Apart from the features of a regular coffee truck described above, a special coffee truck has the following additional features:

**3.1. Extra Storage Bins**  
Our special coffee truck comes with two (2) extra storage bins. These bins are reserved specifically for storing syrup add-ons to enhance our coffee drinks. Examples of these syrups include hazelnut, chocolate, almond, and sweetener (sucrose). Each storage bin has a maximum capacity of 640 fluid ounces.

When it comes to storing add-on ingredients, you can only store a single type in a storage bin—for instance, you can store only vanilla syrup or only hazelnut syrup in one bin. You determine the kind of add-on ingredient you want to store when you “loadout” the truck during the creation process.  

**3.2. The Custom Coffee Drink**  
A Special truck gives customers the freedom to customise their drinks.

We offer three (4) espresso brewing options: the Standard brew, a Strong brew, a Light brew, and a custom brew. The preparation ratio is outlined below.

- Standard brew ratio is **1:18** (See Regular Truck features in Section 2.2 )
- Strong brew ratio is **1:15** (1 part coffee to 15 parts water)
- Light brew ratio is **1:20** (1 part coffee to 20 parts water)
- Custom brew ratio **1:?** (The customer determines the water part.)

Lastly, customers can choose to supplement their drink with one or more syrup add-ons available on the truck.

Consider a customer ordering a Medium Cup Cappuccino, a strong brew with hazelnut syrup, and an extra shot of strong-brew espresso. As the barista prepares the order, the simulation will display a step-by-step process, such as:  

| >>> Preparing Medium Cup… <br> >>> Brewing Strong espresso - 1.89 grams of coffee <br> >>> Adding Milk… <br> >>> Adding Hazelnut Syrup <br> >>> Adding an extra shot of Strong brew espresso -1.89 grams of coffee. <br> >>> Custom Cappuccino Done! |
|:-------------------------------|

#### 4. Milestones

**4.1. MCO1**  
&emsp; 4.1.1. UML Class Diagram for regular truck specifications.  
&emsp; 4.1.2. Java implementation of the Regular truck specifications.  
&emsp; 4.1.3. Text-based implementation (not GUI).

**4.2. MCO2**  
&emsp; 4.2.1. Complete UML Diagram for the regular and special truck specifications.  
&emsp; 4.2.2. Complete Java implementation, following the Model-View-Controller (MVC) design pattern.  
&emsp; 4.2.3. GUI with Mouse-controlled inputs.

#### Source: *Object Oriented Design and Programming (CCPROG3) Major Course Output (MCO) 3rd Trimester, SY 2024 – 2025 Revision 1.2*