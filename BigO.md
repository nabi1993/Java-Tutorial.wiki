![](http://blog.naver.com/rudtjq5724/221093557109)
import java.util.Scanner;
public class BigO {
    public static void main(String[] args) {
        Scanner scanner=new Scanner(System.in);
        int n=scanner.nextInt(); //70000000을
        int count=0;
        for(int  N=1000000;  N<=n; N+=1000000) {
            System.out.print("   N값:" + N + "\t");
            System.out.print(timeCheck(N) + "(ms)   ");
            count++;
           if(count%5==0){
               System.out.println();
           }
        }
    }
    public static void code1(int N){
          int i=0,sum=0;
          i=N;
          while(i>1){
              i=i/2;
              for(int j=0; j<1000000; j++)
                  sum=sum+j;
          }
    }
    public static long timeCheck(int n){

        long  startTime = System.currentTimeMillis();
        code1(n);
        long   endTime =  System.currentTimeMillis();
        return endTime-startTime;
    }
}


