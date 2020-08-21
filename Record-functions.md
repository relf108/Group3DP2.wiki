Below is a list of method signatures and general information for each method available on the Record functions class of API

void InsertRecord(string name, double value, string date) - inserts a record with entered values into the string e.g. name: apple value: 2.5 date: 1243-34-45

void DeleteRecord(int primaryKey) - deletes a record by its primary key

void EditRecord(int targetPrimaryKey, string newName, double newValue, string newDate) - edits a record with the target primary key and changes each value to the new value

void PrintRows() - prints each row in the record table to the console. (Used for testing)

List<SaleRecord> listRows() - returns a list of each row in the record table.

SaleRecord getRecordByID(int primaryKey) - returns a SaleRecord object which represents a record with the given primary key.

void exportTable(string path, string filename) - creates a csv file which contains each record in the db at the directory specified by path with the filename specified by filename.

void DropTable() - Drops the record table. (This would be used in spritnt 3 for db rollover)