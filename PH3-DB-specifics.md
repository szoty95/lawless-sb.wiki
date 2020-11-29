# Database specifics and documentation
We use PostgreSQL database for our Spring backend. Only the backend communicates with the database.

## Here you can see our entities and their relations:

![Entity Relations](https://github.com/szoty95/lawless-sb/blob/documentation/docs/pictures/db_struc.png)

## Tables and their data type:

### User
* Id : integer (unique key)
* Name : string (real name)
* User : string (username)
* Pass : string (password)
* Email : string (email address of the user)

### Order
* Id : integer (unique key)
* Price : double (price of the order)

### Comment
* Id : integer (unique key)
* Message : string (the text inside the comment)
* TimeStamp : Date (the time when the comment was created)

### CAFF
* Id : integer (unique key)
* Price : double (price of the CAFF file)
* File : byte (the file itself in a byte array)

### CIFF
* Id : integer (unique key)
* Caption : string (the caption of the CIFF file)
* Tags : string[] (the tags of the CIFF file)

### CIFF Preview
* Id : integer (unique key)
* Width : double (the width of the preview image)
* Height : double (the height of the preview image)
* File : byte (the preview image inside a byte array) 