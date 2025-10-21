#include <iostream>
#include <string>
using namespace std;

// Function 1: Decimal to Binary
string decimalToBinary(int num) {
    return bitset<16>(num).to_string().substr(bitset<16>(num).to_string().find('1'));
}

// Function 2: Binary to Decimal
int binaryToDecimal(string binaryStr) {
    return stoi(binaryStr, nullptr, 2);
}

// Function 3: Decimal to Hexadecimal
string decimalToHexadecimal(int num) {
 stringstream ss;
    ss << std::hex << num;
    return ss.str();

}

// Function 4: Hexadecimal to Decimal
int hexadecimalToDecimal(string hexStr) {
    return stoi(hexStr, nullptr, 16);
}

// Function 5: Demo (Display fixed number 41 and its binary form)
void demo() {
    int num = 41; // Fixed number
    cout << "Generated fixed integer: " << num << endl;
    cout << "Binary representation: " << decimalToBinary(num) << endl;
}

int main() {
    int choice;
    cout<<"=== welcome to the number convertertool=="<<endl;
    while (true) {
        cout << "\nConversion Menu:\n";
        cout << "1. Convert Decimal to Binary\n";
        cout << "2. Convert Binary to Decimal\n";
        cout << "3. Convert Hexadecimal to Decimal\n";
        cout << "4. Convert Decimal to Hexadecimal\n";
        cout << "5. Demo (Display fixed integer 41)\n";
        cout << "6. Exit\n";
        cout << "Enter your choice (1-6): ";
        cin >> choice;

        if (choice == 1) {
            int num;
            cout << "Enter a decimal number: ";
            cin >> num;
            cout << "Binary representation: " << decimalToBinary(num) << endl;
            //simple extra touch 
            cout << "conversion complete"<<endl
        }
        else if (choice == 2) {
            string binaryStr;
            cout << "Enter a binary number: ";
            cin >> binaryStr;
            cout << "Decimal representation: " << binaryToDecimal(binaryStr) << endl;
        }
        else if (choice == 3) {
            string hexStr;
            cout << "Enter a hexadecimal number: ";
            cin >> hexStr;
            cout << "Decimal representation: " << hexadecimalToDecimal(hexStr) << endl;
        }
        else if (choice == 4) {
            int num;
            cout << "Enter a decimal number: ";
            cin >> num;
            cout << "Hexadecimal representation: " << decimalToHexadecimal(num) << endl;
        }
        else if (choice == 5) {
            demo();
        }
        else if (choice == 6) {
            cout << "Exiting the program." << endl;
            break;
        }
        else {
            cout << "Invalid choice! Please try again." << endl;
        }
    }
    return 0;
