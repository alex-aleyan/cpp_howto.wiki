### WORKING WITH STREAMS:
 * Learn: operating system(terminal) and Vendor Supplied GUI libraries!!!
 * **\>\>** Extraction Operator (cin)
 * **<<** Insertion Operator (cout)

1. Library: a collection of object files that can be linked to your program to provide addtional. This is the most basic form of code reuse. Streams are generally less important for C++  since C++ has evolved to use operatin system or compiler vendorprovided graphical user interface GUI libraries.
1. Streams and Buffers:
    1. streambuf Class: manages buffer, and its member functions provide capability to fill, empty, flush and manipulate the buffer.
    1. ios Class: is the base class to input and output stream classes. This class contains an object of streambuf as its data member (aggregation)
    1. istream and ostream Classes derive from ios class and specialize input/output stream behaviour respectively.
    1. fstream Class provides input/output from files.
1. When a program includes iostream, next objects are automatically created:
    1. ```cin```:	handles input from the standard input, keyboard.
    1. ```cout```:	handles output from the standard input, the console screen.
    1. ```cerr```:	handles unbuffered output to the standard error device, the console screen. Because things are unbuffered, everything sent tocerr is writtento the standard error device immediately, without waiting for the buffer to fill up.
    1. ```clog```:	Handles buffer error messages that are output to the standard error device, the console screen, and is common to be redirected to log file.
1. Member Functions of CIN:
    1. ```get()``` with no parameters: returns a value of a character found and returns EOF (Ctrl + Z on DOS, Ctrl + D on Linux) if the end of file is reached! Example:
        ``` c++
        char ch; 
        while ( (ch = std::cin.get() ) != EOF) 
            {		
                some code comes here
            }
            ```
    1. ```get(charTypeBuffer);``` accepts a buffer of type char and returns an iostream object (std::cin) which allows it to be concantenated as std::cin.get(a).get(b) or std::cin.get(a) >> get(b) which is the same.
    1. ```get(pointerToTypeCharArray, sizeOfArray, TerminatingCharacter = '\n');```: where the first argument is the address of the first byte of the array, the second parameter can be sizeof(par1), and the last one is the terminating character which defaults to \n
    1. ```getline(pointerToTypeCharArray, sizeOfArray);```
    1. ```ignore(MaxNumOfCharacterToIgnore, TerminatingCharacter)```:
				Throws away up to MaxNumofCharacterToIgnore number of characters until a newline character is found. SEE Listing17.8
    1. ```peek()```: allows to take a peek at at what's in the buffer by returning what's in there. Example if (cin.peek() == '#') cin.ignore(1,'#');
    1. ```read()```:
    1. NOTE: ```get()``` leaves the termination character in the input buffer and stops reading the buffer while getline(), but throws away the terminating character!!!
1. Member Functions of COUT:
    1. ```flush()```: used to flush the output buffer and can be used as std::cout << flush() or std::cout.flush
    1. ```put()```: used to write a single character into output buffer and returns an ostream reference so that put() can be concatenated as : std::cout.put('H').put('i);
    1. ```write()```: works just like insertion operator cout << , but accepts the parameter of the maximum number of characters to write std::cout.write(textArray, arraySize); Example: ```cout.write(arrayName, sizeof(arrayName)); cout.write("Hey there", 9); ``` it should be noted that if the size parameter is less than the array size, the text will be trancated and if it's greater than the array size, gibberish residing in the consequent memory block will be printed.
1. Manipulators, Flags and Formatting Instructions: determine which base (hex/decimal) to use, how wide to make the field, and what character to use to fill in that field.
    1. ```cout.width()```: changes the width of the very next output field and reverts to default right after. Ex: cout.width(20) will not truncate text greater than 20 characters but will add white space to text shorter than 20 characters/
    1. ```cout.fill()```: When used with cout,width(), sets a particular character to be used by cout.width() to fill the white space.
    1. ```cout.setf(ios::FLAGNAME)``` controls the iostream Set Flags. next FLAGNAMEs are available: showpoit,showpos, left, right, internal, scientific, fixed,showbase, uppercase, dec, oct, hex. Note: the flags can also be concatenated into insertion operator as: cout << "The number is: " << hex << ourNumber << endl; notice, we use hex and not ios::hex when inserted!
1. Manipulating output summary:
    1. Special Characters:
        - ```'\n'```: New line
        - ```'\r'```: Carriage return
        - ```'\t'```: Tab
        - ```'\\'```: Backlash
        - ```'\ddd'```: Octal number-ASCII character
        - ```'\a'```: Alarm (ring bell)
        -  `Ex: ```cout << "\aAn error occured\t"```
    1. Manipulators that dont require iomanip:
        - ```flush```: flushes the output
        - ```endl```: inserts newline and flushed the output buffer
        - ```oct```: sets output base to octal
        - ```dec```: sets output base to decimal
        - ```hex```: sets output base to hexadecimal
    1. Manipulators that require iomanip:
        - ```setbase(base)```: sets output base(0 = dec, 8 = octal, 10 = dec, 16 = hex)
        - ```setw(width)```: sets minimum output field width
        - ```setfill(ch)```: fills character to be used when width is defined
        - ```setprecision(p)```: sets precision for floating point numbers
        - ```setiosflags(f)```: sets one or more ios flags
        - ```resetiosflags(f)```: resets one or more ios flags.
				Ex: ```cout << setw(12) << setfill('#') << hex << x << endl;```

1. Using the ofstream: 
    1. The **ofstream** type objects are used when data needs to be read from files or written into files. 
    1. Make sure to include the **fstream** library ```#include <fstream>```.

1. condition States:
    1. ```eof()```: returns true if the iostream object has encountered EOF, end of file character.
    1. ```bad()```: returns true if you attempt an invalid operation.
    1. ```fail()```:	returns true anytime bad() is true or an operation fails.
    1. ```good()```; returns true anytime all three of the above are false!
			Note: fIn.good() is a synonym of fIn. Thus, writing if(fIn.good()) is the same as if(fIn)!!!!!!!!!!!

1. Using a file:
    1. First a file has to be opened by declaring an object of ofstream/ifstream class: 
        1. Declaring an object of class ofstream, and naming it fOut. Opening a file for output (to write into the file):
            ```c++
            ofstream fOut("myfile.cpp"); 
            ofstream fOut("myfile.cpp", ios::binary); 
            OR 
            ofstream fOut(arrayName); 
            ofstream fOut(arrayName, ios::binary);
            ```
        1. Declaring an object of class ifstream, and naming it fIn. opening a file for input (to read from the file):
            ```c++
            ifstream fIn("myfile.cpp"); 
            ifstream fIn("myfile.cpp", ios::binary); 
            OR 
            ifstream fIn(arrayName);
            ifstream fIn(arrayName, ios::binary);
            ```
        
        1. Note: it should be noted that if the data to be written into a file is the object data, ios::binary should be used!
    1. You can then use the declared object just as you use the CIN or COUT:
        ```c++
        fOut << "This text will be written directly into the file\n";
        fOut << bufferArray << endl;
        fIn.get(ch); //read a character from a file into char type object.
        ```
    1. Once done with a file stream, remember to close it using close() function as: fIn.close() or fOut.close()
    1. The default behaviour of a stream can be changed using:
        1. ```ios::app``` - Appneds to the end of existing files rather than truncating them
        1. ```ios::ate``` - Places you at the end of the file, but you can write data anywhere in the file. ?????
        1. ```ios::trunc``` - Causes existing files to be truncated; THIS IS THE DEFAULT
        1. ```ios::nocreate``` - if the file does not exist, the open will fail!
        1. ```ios::noreplace``` - if the file does not exist, the open fail!

1. Binary Files VS Text File:
    1. Text files store everything as text which can be inefficient.
    1. C++ provides ios::binary flag to distinguish between a text file and a binary file.
    1. On some systems, all data is stored as binary and binary flag is ignored, or sometimes even illegal!
    1. Binary Files can store: integers, string, entire data structures!!!
    1. All of the data can be written at once using write() method which accepts 2 arguments:
        1. type char pointer to the object (you must cast you object to be a char type pointer: (char *) Objectname;
        1. The number of characters expected to be read/written which can be determined using sizeof() function! Note: when writing and object using binary mode, only the object's data is stored in the file not its methods! Example:
            ```c++
            Cat Barsik(10,3); 
            fout.write((char *) &Barsik, sizeof Barsik); // writing the age and the weight of Barsik into a file
            fin.read((char *) &Shustrik, sizeof Shustrik); // copying the age and the weight of the Barsik from a file into a new Object Shustrik
            ```
1. Command-Line Processing!!! HECK YEAH!!!
    1. Two parameters are often used with main which are argc and argv: ```int main(int argc, char **argv)```
        1. The first argument passed is an integer count of the number of arguments on the command line where the program name itself is count as well! It's a good idea to test this argument to see if the expected number of arguments is received. 
        1. Note: arg[0] is the name of program, arg[1] is the first argument, arg[2] is the second and so on.
        1. The second parameter to main() is an array of pointers to character strings which can be declared to be:
            1. a pointer to a char
            1. a pointer to an array of char
            1. an array of arrays of char
1. Example Code:
    ```c++
    #include <fstream>
    #include <iostream>
    using namespace std;
    
    //#L17.20
    
    class Animal
    {
    public:
      Animal(int weight = 25, long days = 365) :itsWeight(weight), daysAlive(days) {}
      ~Animal() {}
      int GetWeight() const { return itsWeight; }
      long GetDaysAlive()const { return daysAlive; }
      void SetWeight(int weight) { itsWeight = weight; }
      void SetDaysAlive(long days) { daysAlive = days; }
    
    private:
      int itsWeight;
      long daysAlive;
    };
    
    int main(int argc, char **argv)
    {
    
      char fileName[80];
      char buffer[255];
      char textFileExtension[] = ".txt";
      char excelFileExtension[] = ".csv";
      
      cout << "File Name: ";
      cin >> fileName;
    
      printf("The size is %d\n", sizeof(fileName));
      //strcat_s("someString" or &addressOfArray, int sizeOfArray, "textToConcatenate"
      strcat_s(fileName, sizeof(fileName), textFileExtension);
    
      ofstream fout(fileName, ios::app);
        fout << "This line is written directly to the file and you entered: \n";
        cout << "Enter text for the file: ";
        cin.ignore(1, '\n');
        cin.getline(buffer, 255);
        fout << buffer << "\n";
      fout.close();
    
      ifstream fin(fileName);
        cout << "Here is the contents of the file:\n";
        char ch;
        while (fin.get(ch))
          cout << ch;
        cout << "\n***End of file contents.***\n";
      fin.close();
    
    
    //L17.20
      // If the program is executed from the terminal without any additional parameters:
      if (argc != 2)
      {	
        cout << "No argument passed. Terminating the programm... \n" << endl;
        cout << "Usage: " << argv[0] << " <filename>" << endl;
        system("pause");
        return (1);
      }
      
      //	ofstream ObjectName(whereToWrite, binary/text);
      ofstream fout1(argv[1], ios::binary);
      //if the file failed to open:
      if (!fout1)
      {
        cout << "Unable to open " << argv[1] << " for writing.\n";
        system("pause");
        return(1);
      }
    
      // Let's create an object of type Animal and call it a BEAR:
      Animal Bear(50, 100);
      //Remember, write has next syntax: write( &AddresOfArrayToContainTheText, number of bytes including the NULL character); 
      fout1.write((char *) &Bear, sizeof Bear);
      fout1.close();
    
      //	ifstream ObjectName(whereToReadFrom, binary/text);
      ifstream fin1(argv[1], ios::binary);
      if (!fin1)
      {
        cout << "Unable to open " << argv[1] << " for reading.\n";
        system("pause");
        return(1);
      }
    
      Animal BearTwo(1, 1);
    
      cout << "BearTwo weight: " << BearTwo.GetWeight() << endl;
      cout << "BearTwo days: " << BearTwo.GetDaysAlive() << endl;
    
      fin1.read((char *)&BearTwo, sizeof BearTwo);
      cout << "BearTwo weight: " << BearTwo.GetWeight() << endl;
      cout << "BearTwo days: " << BearTwo.GetDaysAlive() << endl;
      fin1.close();
    
    
      system("pause");
      return 0;
    
    }
    ```