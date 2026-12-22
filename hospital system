#include <iostream>
#include <string>
using namespace std;

class Doctor {
private:
    int id;
    string name;
    string specialty;

public:
    Doctor(int i = 0, string n = "", string s = "") {
        id = i;
        name = n;
        specialty = s;
    }

    ~Doctor() {
        cout << "Doctor object destroyed.\n";
    }

    void setDoctor(int i, string n, string s) {
        id = i;
        name = n;
        specialty = s;
    }

    int getId() const { return id; }
    string getName() const { return name; }
    string getSpecialty() const { return specialty; }

    void display() const {
        cout << "Doctor ID: " << id << " | Name: " << name
             << " | Specialty: " << specialty << endl;
    }
};

class Patient {
private:
    int id;
    string name;
    string disease;

public:
    Patient(int i = 0, string n = "", string d = "") {
        id = i;
        name = n;
        disease = d;
    }

    ~Patient() {
        cout << "Patient object destroyed.\n";
    }

    void setPatient(int i, string n, string d) {
        id = i;
        name = n;
        disease = d;
    }

    int getId() const { return id; }
    string getName() const { return name; }
    string getDisease() const { return disease; }

    void display() const {
        cout << "Patient ID: " << id << " | Name: " << name
             << " | Disease: " << disease << endl;
    }
};

class Appointment {
private:
    int doctorId;
    int patientId;
    string date;

public:
    Appointment(int dId = 0, int pId = 0, string dt = "") {
        doctorId = dId;
        patientId = pId;
        date = dt;
    }

    ~Appointment() {
        cout << "Appointment object destroyed.\n";
    }

    void setAppointment(int dId, int pId, string dt) {
        doctorId = dId;
        patientId = pId;
        date = dt;
    }

    void display() const {
        cout << "Appointment -> Doctor ID: " << doctorId
             << " | Patient ID: " << patientId
             << " | Date: " << date << endl;
    }
};

int main() {
    Doctor d1(1, "Dr. Ali", "Cardiology");
    Patient p1(101, "Noor", "Flu");
    Appointment a1(1, 101, "2026-12-10");

    d1.display();
    p1.display();
    a1.display();

    cout << "\n--- After updating data ---\n";
    p1.setPatient(101, "Noor", "Checkup");
    cout << "Updated Patient Disease: " << p1.getDisease() << endl;

    cout << "\n--- Program ending ---\n";
    return 0;
}
