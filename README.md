using System;
using System.Collections.Generic;
using System.Linq;

namespace Lab4
{
    // Базовий клас для деталей (Абстракція та Наслідування)
    public abstract class Part
    {
        public string Maker { get; set; }
        public override bool Equals(object obj) => obj is Part p && Maker == p.Maker;
        public override int GetHashCode() => Maker.GetHashCode();
        public override string ToString() => $"Виробник: {Maker}";
    }

    public class Engine : Part { } // Двигун успадковує Maker
    public class Wheel : Part { }  // Колесо успадковує Maker

    public class Car
    {
        public string Brand { get; }
        private Engine _engine;
        private List<Wheel> _wheels;

        public Car(string brand, Engine e, List<Wheel> w) => (Brand, _engine, _wheels) = (brand, e, w);

        // Методи за завданням
        public void Drive() => Console.WriteLine($"{Brand} їде на двигуні {_engine.Maker}");
        public void Refuel() => Console.WriteLine($"{Brand} заправляється");
        public void ChangeWheel(int i, Wheel w) => _wheels[i] = w;

        // Перевизначення методів Object
        public override string ToString() => $"Авто: {Brand}, Деталей: {_wheels.Count + 1}";
        public override bool Equals(object obj) => obj is Car c && Brand == c.Brand;
        public override int GetHashCode() => Brand.GetHashCode();
    }

    class Program
    {
        static void Main()
        {
            var engine = new Engine { Maker = "V8-Turbo" };
            var wheels = Enumerable.Range(0, 4).Select(_ => new Wheel { Maker = "Michelin" }).ToList();
            
            var myCar = new Car("Audi", engine, wheels);
            
            myCar.Drive();
            myCar.ChangeWheel(0, new Wheel { Maker = "Spare" });
            Console.WriteLine(myCar);
        }
    }
}
