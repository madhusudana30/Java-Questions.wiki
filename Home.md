Welcome to the Java-Questions wiki!

What is the output of below program?

public class Item{
private String value;

//setter and getter
}


Collection<Item> itemSet=new TreeSet<Item>();
Item item=new Item();
item.setValue("Test")
itemSet.add(item);
System.out.println(item.getValue());



Caused by: java.lang.ClassCastException: Item cannot be cast to java.lang.Comparable
	at java.util.TreeMap.compare(Unknown Source)
	at java.util.TreeMap.put(Unknown Source)
	at java.util.TreeSet.add(Unknown Source)
