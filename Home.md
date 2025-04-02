# DAY-1
# StreamAPI:

It is a sequence of elements, processed using operation like filter(),map(),etc. It doesn't store data but performs computation on it. List of operations that are pipelined one after the other to complete one operation

**PURPOSE:** to process a collection of object
*  It works only with objects
*  It has source and destination
*  **Source** --> collection, arrays
*  **Destination** --> collection or variable
---------------------------------------------------------------------------
Source                    | Intermediate Operation   | Terminal Operation |
--------------------------|--------------------------|---------------------
Collections(List,Set,Map) | filter()                 | forEach()          |
Arrays                    | map()                    | collect()          |
Primitive                 | distinct()               | reduce()           |
I/O Streams               | sorted(),etc             | count(),etc        |
---------------------------------------------------------------------------
COLLECTION V/S Stream
-----------------------------------------------------------------------------------
Feature      | Collections              | Stream                                  |
-------------|--------------------------|-----------------------------------------|
Data Storage |  Stores data             |  Does not stores data                   |
Execution    | Eager(Immediate)         |  Lazy                                   |
Iteration    | External (Explicit loop) |  Internal (Uses method)                 |
Re-useability| Can be reused            |  Cannot be used after terminal operation|
-----------------------------------------------------------------------------------
## Types of StreamAPI:
 1) Sequential = Process element one by one
 2) Parallel = Use multiple threads to process elements in parallel for faster performance for large dataset

## CODE:

`package com.practice.streams;
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;
import java.util.stream.IntStream;
import java.util.stream.Stream;
public class StreamAPI {
	public static void main(String[] args) {
		
		//Stream Creations
		//Using Collections.stream()
		List<String> names=Arrays.asList("Arun","Balaji","Shanthosh","Raja");
		names.stream().forEach(System.out::println);
		System.out.println("---------------");
		//Using Arrays.stream()
		int[] numbers= {17,8,20,3};
		IntStream numStream=Arrays.stream(numbers);
		numStream.forEach(System.out::println);
		System.out.println("---------------");
		//Using Stream.of()
		Stream<String> indStream=Stream.of("Africa","America","Asia");
		indStream.forEach(System.out::println);
		System.out.println("---------------");
		//Using Stream.generate()
		Stream<String> genStream=Stream.generate(()->"Shanthosh").limit(5);
		genStream.forEach(System.out::println);
		System.out.println("---------------");
		//Using Stream.iterate()
		Stream<Integer> iteStream=Stream.iterate(5, n-> n+1).limit(5);
		iteStream.forEach(System.out::println);
		System.out.println("---------------");
		
		//Intermediate and Terminal Operations
		//filter()
		List<String> filtername=names.stream().filter(name -> name.startsWith("S")).collect(Collectors.toList());
		System.out.println(filtername);
		System.out.println("---------------");
		//map()
		List<String> mapname=names.stream().map(String::toUpperCase).collect(Collectors.toList());
		System.out.println(mapname);
		System.out.println("---------------");
		//sorted()
		List<Integer> array=Arrays.asList(17,8,20,3,17);
		List<Integer> sortnum=array.stream().sorted().collect(Collectors.toList());
		System.out.println(sortnum);
		System.out.println("---------------");
		//distinct()
		List<Integer> distnum=array.stream().distinct().collect(Collectors.toList());
		System.out.println(distnum);
		System.out.println("---------------");
		//Count()
		long count=array.stream().count();
		System.out.println(count);
		System.out.println("---------------");
		//reduce()
		int sumarray=array.stream().reduce(0, Integer::sum);
		System.out.println(sumarray);
	}
}
`
## Output:
Arun
Balaji
Shanthosh
Raja
---------------
17
8
20
3
---------------
Africa
America
Asia
---------------
Shanthosh
Shanthosh
Shanthosh
Shanthosh
Shanthosh
---------------
5
6
7
8
9
---------------
[Shanthosh]
---------------
[ARUN, BALAJI, SHANTHOSH, RAJA]
---------------
[3, 8, 17, 17, 20]
---------------
[17, 8, 20, 3]
---------------
5
---------------
65