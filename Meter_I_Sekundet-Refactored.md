using System.Text;

namespace Vindhastighedskonverter
{
    class Meter_I_Sekundet
    {
        public void meterisekundet()
        {
            Console.Clear();

            Console.WriteLine("Skriv et tal her for at convertere det");
            Console.WriteLine("");
            Console.Write("--->: ");
            var ms = Convert.ToDouble(Console.ReadLine());

            //Har lavet mathematicen så hvis du trykker på m/s så hvis du siger 71 så ville du komme i km/t
            var totalkmt = ms * 3.6;
            var totalmph = ms * 2.24;
            var totalknots = ms * 1.94;

            ConsoleKeyInfo Cho1;
            Console.WriteLine();
            Console.WriteLine("Hvad vil du convertere dit tal til");
            Console.WriteLine("[A] km/t [B] mph [C] knots");
            Cho1 = Console.ReadKey(true);
            if (Cho1.Key == ConsoleKey.A)
            {
                Console.WriteLine();
                Console.WriteLine("m/s to km/t: {0}", totalkmt);
                Console.ReadKey();
            }
            if (Cho1.Key == ConsoleKey.B)
            {
                Console.WriteLine();
                Console.WriteLine("m/s to mph: {0}", totalmph);
                Console.ReadKey();
            }
            if (Cho1.Key == ConsoleKey.C)
            {
                Console.WriteLine();
                Console.WriteLine("m/s to knots: {0}", totalknots);
                Console.ReadKey();
               
                return;
            }
        }
    }
}
