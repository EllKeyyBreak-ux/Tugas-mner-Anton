#include <iostream>
using namespace std;

int main() {
    int nilaiArray[5] = {85, 92, 78, 65, 88};
    int max = nilaiArray[0];
    int min = nilaiArray[0];
    
    // Mencari nilai terbesar dan terkecil
    for(int i = 1; i < 5; i++) {
        if(nilaiArray[i] > max) max = nilaiArray[i];
        if(nilaiArray[i] < min) min = nilaiArray[i];
    }
    
    cout << "Nilai terbesar: " << max << endl;
    cout << "Nilai terkecil: " << min << endl;
    
    // Menentukan kelulusan
    for(int i = 0; i < 5; i++) {
        cout << "Nilai " << nilaiArray[i] << ": ";
        if(nilaiArray[i] >= 75) cout << "LULUS" << endl;
        else cout << "TIDAK LULUS" << endl;
    }
    
    return 0;
}
