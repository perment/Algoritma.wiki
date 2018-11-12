// my second program in C++
#include <iostream>
using namespace std;

int main ()
{
    int hadir,tugas,uts,uas;
    int p_hadir,p_tugas,p_uts,p_uas;
    
    int result;
    
//  Input
    std::cout << "Input Hadir(14) : \n";
    std::cin  >> hadir;
    
    std::cout << "Input Tugas(100) : \n";
    std::cin >> tugas;
    
    std::cout << "Input UTS(100) : \n";
    std::cin >> uts;
    
    std::cout << "Input UAS(100) : \n";
    std::cin >> uas;
    
//  Process
    p_hadir = (hadir*10)/14;
    p_tugas = tugas*0.2;
    p_uts   = uts*0.3;
    p_uas   = uas*0.4;
    
    result   = p_hadir+p_tugas+p_uts+p_uas;
    
//  Output
    std::cout << "\n";
    std::cout << "Result :";
    std::cout << "\n";
    std::cout << result;
    std::cout << "\n";
    
//  Grade & Kelulusan
    if(result >= 85){
        std::cout << "Grade A \nLulus";
    } 
    else if(result >= 75 && result <= 85){
        std::cout << "Grade B \nLulus";
    }
    else if(result >= 65 && result < 75){
        std::cout << "Grade C \nLulus Bersyarat";
    }
    else if(result >= 55 && result < 65){
        std::cout << "Grade D \nTidak Lulus";
    } else{
        std::cout << "Grade E \nTidak Lulus";
    }
    
    return 0;
}
