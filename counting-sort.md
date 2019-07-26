카운팅 정렬의 시간 복잡도는 O(n) 타 정렬보다 빠르지만 단점이 있다... 카운팅 배열을 만들어야하는데 이에 따라서 메모리 용량이 경우에
따라서 굉장히 커지는 상황이 벌어질 수 있다. 상황에 따라서 해야할듯... 카운팅 소트가 안된다면 퀵소트가 좋은 대안이 될 것!

void countSort(vector <int>& arr) 

{ 

    int max = *max_element(arr.begin(), arr.end()); 
    int min = *min_element(arr.begin(), arr.end()); 
    int range = max - min + 1; 
      
    vector<int> count(range), output(arr.size()); 
    for(int i = 0; i < arr.size(); i++) 
        count[arr[i]-min]++; 
          
    for(int i = 1; i < count.size(); i++) 
           count[i] += count[i-1]; 
    
    for(int i = arr.size()-1; i >= 0; i--) 
    {  
         output[ count[arr[i]-min] -1 ] = arr[i];  
              count[arr[i]-min]--;  
    } 
      
    for(int i=0; i < arr.size(); i++) 
            arr[i] = output[i]; 
} 
  
void printArray(vector <int> & arr)  

{  

    for (int i=0; i < arr.size(); i++)  
        cout << arr[i] << " ";  
    cout << "\n";  
} 
  
int main() 

{ 

    vector<int> arr = {-5, -10, 0, -3, 8, 5, -1, 10}; 
    countSort (arr); 
    printArray (arr); 
    return 0; 
} 