Primary:

using ArraysAndLists;

Rugby.AddRugbyShit();
Rugby.PrintArray();
namespace ArraysAndLists
{
    class Program
    {
        static void main(string[] args)
        {
            //Rugby.AddRugbyShit();
            //Rugby.PrintArray();


        }
    }
}
![image](https://user-images.githubusercontent.com/85353194/164214293-605cedfd-33dc-4390-818a-5e2e45d0a0fe.png)


Array: 



using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ArraysAndLists
{
    internal class Rugby
    {
        public static string[] RugbyShit = new string[5];
        public static int counter = 0;
        public static void AddRugbyShit()
        {
            RugbyShit[0] = "Xander";
            RugbyShit[1] = "Lars";
            RugbyShit[2] = "Casper";
            RugbyShit[3] = "Lucas";
            RugbyShit[4] = "Somebody i use to know";
            //RugbyShit[5] = "NoNoNoNo";
        }

        //internal static void PrintArray()
        //{
        //    foreach (var item in RugbyShit)
        //    {
        //        Console.WriteLine(item);
        //    }


        //for (int i = 0; i < RugbyShit.Length; i++)
        //{
        //    Console.WriteLine(RugbyShit[i] + " " + 1);
        //}


        internal static void PrintArray()
        { 
            while (counter < RugbyShit.Length)
            {
                Console.WriteLine(RugbyShit[counter]);
                counter++;
            }
        }
    }
}
![image](https://user-images.githubusercontent.com/85353194/164214469-60e1e205-ff02-4ba2-a97a-b7861ad30235.png)

List:
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ArraysAndLists
{
    internal class Rugby
    {
        public static string[] RugbyShit = new string[5];
        public static int counter = 0;
        public static void AddRugbyShit()
        {
            RugbyShit[0] = "Xander";
            RugbyShit[1] = "Lars";
            RugbyShit[2] = "Casper";
            RugbyShit[3] = "Lucas";
            RugbyShit[4] = "Somebody i use to know";
            //RugbyShit[5] = "NoNoNoNo";
        }

        //internal static void PrintArray()
        //{
        //    foreach (var item in RugbyShit)
        //    {
        //        Console.WriteLine(item);
        //    }


        //for (int i = 0; i < RugbyShit.Length; i++)
        //{
        //    Console.WriteLine(RugbyShit[i] + " " + 1);
        //}


        internal static void PrintArray()
        { 
            while (counter < RugbyShit.Length)
            {
                Console.WriteLine(RugbyShit[counter]);
                counter++;
            }
        }
    }
}

![image](https://user-images.githubusercontent.com/85353194/164214555-39155414-d531-47d1-9a9f-28fde268e060.png)
