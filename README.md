# Nishtar-Hospital
this is C++ program that shows the daily data of patients

#include <bits/stdc++.h>
using namespace std;
int main(){
    int period{},doctors{7},treated{},untreated{};
    int day{},patients{};
    cout<<"enter total number of days : ";
    cin >> period;
    for(day = 1;day <= period; day++) {
        cout<<"\nenter number of patient of day "<<day<<": ";
        cin >> patients;
        if (patients <= doctors) {
            treated += patients;
        } else {
            untreated += (patients - doctors);
            treated+=doctors;
        }
        cout<<"today treated patients "<<treated;
        cout<<"\ntoday untreated patients "<<untreated;
         if (day % 3 == 0) {
            if (untreated > treated) {
                cout<<"\nuntreated patients is greater than treated patients";
                cout<<"\ndoctor appointed";
                doctors++;
            }
        }
    }
    cout << "\nTreated patients " << treated << endl;
    cout << "Untreated patients " << untreated << endl;
    cout<<"Total doctors "<<doctors;
    
}
