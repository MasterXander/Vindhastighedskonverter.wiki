using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Vindhastighedskonverter
{
    class Kilometer_I_Timen
    {
        public void kilometeritimen()
        {
            Console.Clear();

            Console.WriteLine("Skriv et tal her for at convertere det");
            Console.WriteLine("");
            Console.Write("--->: ");
            var kmt = Convert.ToDouble(Console.ReadLine());

            var totalms = kmt * 0.2778;
            var totalmph = kmt * 0.621371192;
            var totalknots = kmt * 0.539956803;

            ConsoleKeyInfo Cho2;
            Console.WriteLine();
            Console.WriteLine("Hvad vil du convertere dit tal til");
            Console.WriteLine("[A] m/s [B] mph [C] knots");
            Cho2 = Console.ReadKey(true);
            if (Cho2.Key == ConsoleKey.A)
            {
                Console.WriteLine();
                Console.WriteLine("km/t to ms: {0}", totalms);
                Console.ReadKey();
            }
            if (Cho2.Key == ConsoleKey.B)
            {
                Console.WriteLine();
                Console.WriteLine("km/t to mph: {0}", totalmph);
                Console.ReadKey();
            }
            if (Cho2.Key == ConsoleKey.C)
            {
                Console.WriteLine();
                Console.WriteLine("km/t to knots: {0}", totalknots);
                Console.ReadKey();
            }
        }
    }
    }
}
