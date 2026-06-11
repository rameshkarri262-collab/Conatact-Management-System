#include <iostream>
#include <string>
#include <vector>
#include <limits>   // ✅ Required for numeric_limits

struct Contact {
    std::string name;
    std::string phone;
    std::string email;
    std::string address;
};

std::vector<Contact> contacts;

void addContact()
{
    Contact contact;

    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

    std::cout << "ENTER NAME : ";
    std::getline(std::cin, contact.name);

    std::cout << "ENTER PHONE NUMBER : ";
    std::getline(std::cin, contact.phone);

    std::cout << "ENTER EMAIL ID : ";
    std::getline(std::cin, contact.email);

    std::cout << "ENTER ADDRESS : ";
    std::getline(std::cin, contact.address);

    contacts.push_back(contact);

    std::cout << "CONTACT ADDED SUCCESSFULLY!\n\n";
}

void displayContacts()
{
    if (contacts.empty()) {
        std::cout << "NO CONTACTS FOUND.\n\n";
        return;
    }

    std::cout << "ALL CONTACTS:\n\n";

    for (size_t i = 0; i < contacts.size(); ++i)
    {
        std::cout << "NAME : " << contacts[i].name << '\n';
        std::cout << "PHONE : " << contacts[i].phone << '\n';
        std::cout << "EMAIL : " << contacts[i].email << '\n';
        std::cout << "ADDRESS : " << contacts[i].address << "\n\n";
    }
}

void searchContactByName()
{
    if (contacts.empty()) {
        std::cout << "NO CONTACTS FOUND.\n";
        return;
    }

    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

    std::string name;
    std::cout << "ENTER NAME TO SEARCH : ";
    std::getline(std::cin, name);

    bool found = false;

    std::cout << "SEARCH RESULTS:\n\n";

    for (size_t i = 0; i < contacts.size(); ++i)
    {
        if (contacts[i].name == name)
        {
            std::cout << "NAME : " << contacts[i].name << '\n';
            std::cout << "PHONE : " << contacts[i].phone << '\n';
            std::cout << "EMAIL : " << contacts[i].email << '\n';
            std::cout << "ADDRESS : " << contacts[i].address << "\n\n";
            found = true;
        }
    }

    if (!found)
    {
        std::cout << "NO CONTACT FOUND WITH THE NAME: " << name << '\n';
    }
}

int main()
{
    int numContacts;

    std::cout << "HOW MANY CONTACTS DO YOU WANT TO ADD? ";
    std::cin >> numContacts;

    for (int i = 0; i < numContacts; ++i)
    {
        addContact();
    }

    int choice;

    do {
        std::cout << "\n1. ADD CONTACT\n";
        std::cout << "2. DISPLAY ALL CONTACTS\n";
        std::cout << "3. SEARCH CONTACT BY NAME\n";
        std::cout << "4. EXIT\n";
        std::cout << "Enter your choice: ";
        std::cin >> choice;

        switch (choice) {
        case 1:
            addContact();
            break;
        case 2:
            displayContacts();
            break;
        case 3:
            searchContactByName();
            break;
        case 4:
            std::cout << "Exiting...\n";
            break;
        default:
            std::cout << "Invalid choice. Try again.\n";
        }

    } while (choice != 4);

    return 0;
}