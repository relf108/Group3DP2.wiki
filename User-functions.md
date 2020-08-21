Below is a list of method signatures and general information for each method available on the User functions class of API

void InsertUser(string name, bool role) - inserts a user with the given name and role. (true for admin, false for user) Throws an exception if the username is already taken.

void DeleteUser(string userName) - deletes a user by username and throws an exception of the user doesn't exist 

TODO ...