# Variable1
### _**용어정리**_
>*  F2번으로 파일명 수정 가능   
>*  변수 : 프로그램 진행 중 발생하는 데이터의 임시 저장   
>*  데이터 담는 그릇   
>*  데이터는 수정 가능 phonecost=10000 20000 ok   
>*  변수만들기   
>*  자료형(그릇) 변수명(그릇 이름)      
>>### 변수명   
>>*  자유롭되 몇가지 제한   
>>*  자바문법x(예약어), 숫자로 시작x   
>>*  소문자로 시작o =>  약속   
>>*  띄어쓰기 대신 _ 또는 낙타체   
>>*  특수문자는 _만 ($도 가능)   
>>*  자바문법을 꼭 써야되면 앞에 _   
***
<pre>
<code>	
public class Variable1 {
	public static void main(String[] args) {

		
		>_**내 나이를 저장**_
		>int myAge; // myAge라는 그릇을 만든거
		myAge = 20; // myAge에 20을 담음
		System.out.println(myAge);
		System.out.println("myAge");

		// 핸드폰 가격 저장하기 - phoneCost
		int phoneCost;     // 변수 선언
		phoneCost = 1000;  // 초기화
		System.out.println(phoneCost);
		
		phoneCost = 2000;
		System.out.println(phoneCost);
		
		
  		int phoneCost2 = 5000;  // 37, 38줄 한번에  (선언 초기화 한번에)  
		
  		System.out.print("폰 가격 : ");
  		System.out.print(phoneCost2);
  		System.out.println("$");
		
		int phoneCost3 = 2000;
		
		//Test
		//변수명 작명은 영어로
		// 신발 사이즈 : 260mm
		
		int shoessize = 260;
				
		System.out.print("신발 사이즈 : ");
		System.out.print(shoessize);
		System.out.println("mm");
		
		// 저거 한줄만 써서 나오게
		System.out.println("신발 사이즈 : " + shoessize + "mm" );
		
		shoessize = 280;
		System.out.println("신발 사이즈 : " + shoessize + "mm" );
		
	}

}
</code>
</pre>