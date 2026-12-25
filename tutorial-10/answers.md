# Question 1
```java
public abstract class DiscountPolicy{

    public abstract double computeDiscount(int count, double itemCost);
}
```

```java
public class BulkDiscount extends DiscountPolicy{
    private int minimum;
    private double discountRate;

    public BulkDiscount(int minimum, double discountRate){
        this.minimum = minimum;
        this.discountRate = discountRate;
    }

    @Override
    public double computeDiscount(int count, double itemCost){
        if(count > minimum){
            return count * itemCost * discountRate;
        }
        return 0;
    }
}
```

```java
public class OtherDiscount extends DiscountPolicy{
    public double getRate(int count){
        if(count > 8){
            return 0.30;
        } else if(count >= 6){
            return 0.20;
        } else if(count >= 3){
            return 0.10;
        } else {
            return 0;
        }
    }

    @Override
    public double computeDiscount(int count, double itemCost){
        return cost * itemCost * getRate(count);
    }
}
```

```java
public class combineDiscount extends DiscountPolicy{
    private DiscountPolicy first;
    private DiscountPolicy second;

    public combineDiscount(DiscountPolicy first, DiscountPolicy second){
        this.first = first;
        this.second = second;
    }

    @Override
    public double computeDiscount(int count, double itemCost){
        double firstDiscount = first.computeDiscount(count, itemCost);
        double secondDiscount = second.computeDiscount(count, itemCost);
        return Math.max(firstDiscount, secondDiscount);
    }
}
```

```java
