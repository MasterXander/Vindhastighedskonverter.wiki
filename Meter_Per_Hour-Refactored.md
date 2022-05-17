using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Vindhastighedskonverter
{
    class Meter_Per_Hour
    {
        public void meterperhour()
        {
            Console.Clear();

            Console.WriteLine("Skriv et tal her for at convertere det");
            Console.WriteLine("");
            Console.Write("--->: ");
            var mph = Convert.ToDouble(Console.ReadLine());

            var totalkmt = mph * 1.609344;
            var totalms = mph * 0.44704;
            var totalknots = mph * 0.868976242;

            ConsoleKeyInfo Cho3;
            Console.WriteLine();
            Console.WriteLine("Hvad vil du convertere dit tal til");
            Console.WriteLine("[A] km/t [B] m/s [C] knots");
            Cho3 = Console.ReadKey(true);
            if (Cho3.Key == ConsoleKey.A)
            {
                Console.WriteLine();
                Console.WriteLine("mph to km/t: {0}", totalkmt);
                Console.ReadKey();
            }
            if (Cho3.Key == ConsoleKey.B)
            {
                Console.WriteLine();
                Console.WriteLine("mph to m/s: {0}", totalms);
                Console.ReadKey();
            }
            if (Cho3.Key == ConsoleKey.C)
            {
                Console.WriteLine();
                Console.WriteLine("mph to knots: {0}", totalknots);
                Console.ReadKey();
            }
        }
    }
    }
}
