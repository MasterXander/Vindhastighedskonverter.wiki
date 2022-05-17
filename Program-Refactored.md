//double ms, kmt, mph, knots, totalkmt, totalmph, totalknots, totalms;

namespace Vindhastighedskonverter
{
    class Program
    {
        public void Main(string[] args)
        {
            bool backtop = true;
            while (backtop)
            {
                Console.Clear();

                ConsoleKeyInfo Cho;

                Console.SetCursorPosition(2, 2);
                Console.WriteLine("hvorfor en Vindhastighedskonverter vil du gerne convertere");

                Console.SetCursorPosition(2, 4);
                Console.WriteLine("Tryk på en af tasterne (A/B/C/D/Q)");

                Console.SetCursorPosition(2, 6);
                Console.WriteLine("[A] m/s [B] km/t [C] mph [D] knots [Q] Quit");

                Console.SetCursorPosition(4, 8);
                Console.Write("Vælg funktion: ");

                Cho = Console.ReadKey(true);

                if (Cho.Key == ConsoleKey.A)
                {
                    Meter_I_Sekundet ms = new Meter_I_Sekundet();
                    ms.meterisekundet();
                }
                if (Cho.Key == ConsoleKey.B)
                {
                    Kilometer_I_Timen kmt = new Kilometer_I_Timen();
                    kmt.kilometeritimen();
                }
                if (Cho.Key == ConsoleKey.C)
                {
                    Meter_Per_Hour mph = new Meter_Per_Hour();
                    mph.meterperhour();
                }
                if (Cho.Key == ConsoleKey.D)
                {
                    Knots knots = new Knots();
                    knots.knots();
                }
                if (Cho.Key == ConsoleKey.Q)
                {
                    break;                    
                }
            }
            backtop = false;
        }
    }
}


    
            
    
        
  
