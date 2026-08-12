# lcm-of-anumber
finding a lcm number
import java.util.Scanner;
public class Lcm{
public static void main(String[] args)
{
    Scanner s=new Scanner(System.in);
    System.out.println("enter the number");
    int a=s.nextInt();
    int b=s.nextInt();
    System.out.println(find(a,b));
}
private static String find(int a,int b)
{
    int LCM=a>b?a:b;
    while(true)
    {
        if(LCM%a==0 && LCM%b==0)
        {
            return "LCM OF"+a+"and"+b +"is"+LCM;
        }
        LCM++;
    }
}
}
