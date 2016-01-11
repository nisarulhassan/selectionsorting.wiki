#include<iostream.h>
#include<conio.h>
#include<stdio.h>
#include<stdlib.h>
void selectionSort(int[]);
void main()
{
   clrscr();
   int arr[7],val;
   for(int i=0;i<7;i++)
   {
       cout<<"enter the value in array"<<endl;
       cin>>arr[i];
   }
selectionSort(arr);
getch();
}
void selectionSort(int arr[])
{
   int i,j,k,temp,min;
   for(i=0;i<7;i++)
   {
      min=arr[i];
    for(j=1;j<7;j++)
    {
      if(arr[j]<min)
      {
	 min=arr[j];
	 k=j;
      }
    }
    temp=arr[i];
    arr[i]=arr[k];
    arr[k]=temp;
   }
cout<<"Sort values"<<endl;
for(int l = 0; l < 7; l++)
{
   cout<<arr[l]<<endl;
}
}


