using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Vindhastighedskonverter
{
    class Knots
    {
        public void knots()
        {
            Console.Clear();

            Console.WriteLine("Skriv et tal her for at convertere det");
            Console.WriteLine("");
            Console.Write("--->: ");
            var knots = Convert.ToDouble(Console.ReadLine());

            var totalkmt = knots * 1.85200;
            var totalmph = knots * 1.15077945;
            var totalms = knots * 0.51;

            ConsoleKeyInfo Cho4;
            Console.WriteLine();
            Console.WriteLine("Hvad vil du convertere dit tal til");
            Console.WriteLine("[A] km/t [B] mph [C] m/s");
            Cho4 = Console.ReadKey(true);
            if (Cho4.Key == ConsoleKey.A)
            {
                Console.WriteLine();
                Console.WriteLine("knots to km/t: {0}", totalkmt);
                Console.ReadKey();
            }
            if (Cho4.Key == ConsoleKey.B)
            {
                Console.WriteLine();
                Console.WriteLine("knots to mph: {0}", totalmph);
                Console.ReadKey();
            }
            if (Cho4.Key == ConsoleKey.C)
            {
                Console.WriteLine();
                Console.WriteLine("knots to m/s: {0}", totalms);
                Console.ReadKey();
            }
        }
    }
    }
}
