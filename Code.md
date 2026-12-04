     #include <stdio.h>
     int main()
    {
   
    int num[5];
    int uni[5];
    int i,j,k,n1,n2;
    int kin[10];
   
    printf("Enter first array: \n");
    for(i=0;i<5;i++)
        {
            scanf("%d",&num[i]);
        }

    printf("\n Enter second array:\n");
    for(i=0;i<5;i++)
        {
            scanf("%d",&uni[i]);
        }
 
    for(i=0;i<4;i++)
        {
            for(j=0;j<4-i;j++)
                {
                    if(num[j] > num[j+1])
                    {
                        n1 = num[j];
                        num[j] = num[j+1];
                        num[j+1] = n1;
                    }
                }
        }
  
    for(i=0;i<4;i++)
        {
            for(j=0;j<4-i;j++)
                {
                    if(uni[j] > uni[j+1])
                    {
                        n2 = uni[j];
                        uni[j] = uni[j+1];
                        uni[j+1] = n2;
                    }
                }
        }
    k=0;
    i=0;
    j=0;
    while(i<5 && j<5)
        {
            if(num[i] > uni[j])
            {
                kin[k] = uni[j];
                k++;
                j++;
            }
            else
            {
                kin[k] = num[i];
                k++;
                i++;
            }
        }
   
    while(i<5)
        {
            kin[k] = num[i];
            i++;
            k++;
        }
    
    while(j<5)
        {
            kin[k] = uni[j];
            j++;
            k++;
        }
        
        printf("\nThe combined array is:\n ");
        for(i=0;i<10;i++)
        {
            printf("%d\t",kin[i]);
        }
    return(0);
}
