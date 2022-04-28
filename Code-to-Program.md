
double ms, kmt, mph, knots, totalkmt, totalmph, totalknots, totalms;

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
        Console.Clear();

        Console.WriteLine("Skriv et tal her for at convertere det");
        Console.WriteLine("");
        Console.Write("--->: ");
        ms = Convert.ToDouble(Console.ReadLine());

        //Har lavet mathematicen så hvis du trykker på m/s så hvis du siger 71 så ville du komme i km/t
        totalkmt = ms * 3.6;
        totalmph = ms * 2.24;
        totalknots = ms * 1.94;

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
        }
    }
    if (Cho.Key == ConsoleKey.B)
    {
        Console.Clear();

        Console.WriteLine("Skriv et tal her for at convertere det");
        Console.WriteLine("");
        Console.Write("--->: ");
        kmt = Convert.ToDouble(Console.ReadLine());

        totalms = kmt * 0.2778;
        totalmph = kmt * 0.621371192;
        totalknots = kmt * 0.539956803;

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
    if (Cho.Key == ConsoleKey.C)
    {
        Console.Clear();

        Console.WriteLine("Skriv et tal her for at convertere det");
        Console.WriteLine("");
        Console.Write("--->: ");
        mph = Convert.ToDouble(Console.ReadLine());

        totalkmt = mph * 1.609344;
        totalms = mph * 0.44704;
        totalknots = mph * 0.868976242;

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
    if (Cho.Key == ConsoleKey.D)
    {
        Console.Clear();

        Console.WriteLine("Skriv et tal her for at convertere det");
        Console.WriteLine("");
        Console.Write("--->: ");
        knots = Convert.ToDouble(Console.ReadLine());

        totalkmt = knots * 1.85200;
        totalmph = knots * 1.15077945;
        totalms = knots * 0.51;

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
    if (Cho.Key == ConsoleKey.Q)
    {
        break;
    }
}
backtop = false;
