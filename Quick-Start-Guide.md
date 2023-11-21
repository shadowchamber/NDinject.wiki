# Installation

## Git clone

The fastest way to start using this module is to clone it from git into AOSService\PackagesLocalDirectory

On cloud hosted environments AOSService is usually on disk k: so open command line and run commands:

    k:
    cd k:\AOSService\PackagesLocalDirectory
    git clone https://github.com/shadowchamber/NDinject.git

On self hosted VHD environments AOSService is usually on disk c: so open command line and run commands:

    c:
    cd c:\AOSService\PackagesLocalDirectory
    git clone https://github.com/shadowchamber/NDinject.git

Then open visual studio and build module NDinject

## Deployable package

Alternatively you can install latest deployable package from [releases](https://github.com/shadowchamber/NDinject/releases)

# Example usage

Let's imagine we have some service class ExampleCalcService for calculation which required by ExampleClass where we use it

    public interface IExampleCalcService
    {
        int someMethod(int _a, int _b){}
    }

    public class ExampleCalcService implements IExampleCalcService
    {
        int someMethod(int _a, int _b)
        {
            return _a - _b;
        }
    }

    public class ExampleClass
    {
        private IExampleCalc calc;

        public void new(IExampleCalc _calc)
        {
            calc = _calc;
        }

        int someUsage(int _a, int _b)
        {
            return calc.someMethod(_a, _b) + 10;
        }
    }

When we want to use it we do

    public static void main(Args _args)
    {
        ExampleCalcClass calc = new ExampleCalcClass();
        ExampleClass example = new ExampleClass(calc);
    }

but if we have a lot of dependencies it is not so easy to initialize so InjectND inversion of control container can do such work for you

    public static void main(Args _args)
    {
        var ioc = InjectDN::construct()
                    .withBound(classStr(IExampleCalcClass), classStr(ExampleCalcClass))
                    .withSelfBound(classStr(ExampleClass));

        ExampleClass example = ioc.get(classStr(ExampleClass));
    }

you even can omit registration (using withBound methods) if you have only one implementation of the interface (except mocks which names ended with 'Mock') but I'd recommend to set bindings manually if starting time is critical for you cause if you omit binding InjectND will find implementation automatically which could take some time
