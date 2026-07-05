# Diseño de Clases - Bank App

```mermaid
classDiagram
    class ICreditCard {
        <<interface>>
        +GetCardType() string
        +GetCreditLimit() int
        +GetAnnualCharge() int
    }
    class MoneyBack {
        +GetCardType() string
        +GetCreditLimit() int
        +GetAnnualCharge() int
    }
    class Platinum {
        +GetCardType() string
        +GetCreditLimit() int
        +GetAnnualCharge() int
    }
    class Titanium {
        +GetCardType() string
        +GetCreditLimit() int
        +GetAnnualCharge() int
    }
    class CreditCardFactory {
        +GetCreditCard(cardType: string) ICreditCard
    }
    class CreditCardFactoryMethod {
        <<abstract>>
        #MakeProduct()* ICreditCard
        +CreateProduct() ICreditCard
    }
    class MoneyBackFactoryMethod {
        #MakeProduct() ICreditCard
    }
    class PlatinumFactoryMethod {
        #MakeProduct() ICreditCard
    }
    class TitaniumFactoryMethod {
        #MakeProduct() ICreditCard
    }

    ICreditCard <|.. MoneyBack
    ICreditCard <|.. Platinum
    ICreditCard <|.. Titanium

    CreditCardFactoryMethod <|-- MoneyBackFactoryMethod
    CreditCardFactoryMethod <|-- PlatinumFactoryMethod
    CreditCardFactoryMethod <|-- TitaniumFactoryMethod

    MoneyBackFactoryMethod ..> MoneyBack : creates
    PlatinumFactoryMethod ..> Platinum : creates
    TitaniumFactoryMethod ..> Titanium : creates
```
