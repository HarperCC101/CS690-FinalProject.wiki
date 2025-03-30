# Layered Architecture

1. **Users**: actors who use the budget management system <br>
    → The **Users** provide _Input_ to the **Console Interface** <br>
    ← The **Users** receive _Output_ from the **Console Interface**
2. **Console Interface**: a text-based user interface <br>
    → The **Console Interface** sends user _Commands & Data_ to the **Budget Logic** to be processed <br>
    ← The **Console Interface** receives _Display Data_ from the **Budget Logic**
3. **Budget Logic**: a .NET application that carries out the business logic, including budget calculations, data updates, and rule checks <br>
    → The **Budget Logic** sends _Budget Data_ to the **File Storage (SQLite)** <br>
    ← The **Budget Logic** receives _Budget Data_ from the **File Storage (SQLite)**
4. **File Storage (SQLite)**: translates the budget data into SQL queries <br>
    → The **File Storage (SQLite)** sends _Queries_ to the **SQLite Data Files** <br>
    ← The **File Storage (SQLite)** retrieves the _Query Results_ from the **SQLite Data Files**
5. **SQLite Data Files**: physical files that store the application's data in the SQLite database format

![Layered Architecture](https://github.com/user-attachments/assets/8170cf66-bc75-485c-ad69-8f22e0a7609f)

# Model-View-Controller (MVC) Architecture

1. → The **Users** send _User Input_ (Commands & Data) to the **Controller**
2. → The **Controller** sends the budget _Data Request_ to the **Model** <br>
   ← The **Controller** receives the budget _Data Request_ from the **Model**
3. → The **Model** sends the _Data Update_ to the **View** for display
4. → The **View** sends the _View Update_ request to the **Controller** <br>
   ← The **View** receives the _View Update_ request from the **Controller**
5. → The **View** sends _Display Data_ to the **Users**