# CDMain1
###  _**Conditional Stmt조건문 (if)**_
if(조건식) : 조건이 참 일 때 실행 될 문장 
→if문, else (둘 중 하나. 맞냐 아니냐)
***
### Problem1) 나이가 70 이상이면 "안녕하십니까" 출력, 아니면 "어리시네요" 를 출력하시오.
Solution1)
<pre>
<code>public class CDMain1 {
	public static void main(String[] args) {	

                int age = 70;
		if (age >= 70) {
			System.out.println("안녕하십니까");
		} else {
			System.out.println("어리시네요");
		}</code>
</pre>
Solution2)
<pre>
<code>public class CDMain1 {
	public static void main(String[] args) {	
		String msg = age >= 70 ? "안녕하십니까" : "어리시네요";
		System.out.println(msg);</code>
</pre>
***
### Problem2) 나이가 홀수이고, 10살 미만이면 "ㅋㅋㅋ" 아니면 "ㅎㅎㅎ" 를 출력하시오. (조건문 만을 사용)
Solution)
<pre>
<code>public class CDMain1 {
	public static void main(String[] args) {	
		int age2 = 3;
		
		if (age2 % 2 == 1 && age2 < 10) {
			System.out.println("ㅋㅋㅋ");
		} else {
			System.out.println("ㅎㅎㅎ");
		}
	}
}</code>
</pre>
***	
### Problem3) 나이가 1살 초과 5살 미만이면 "ㅎㅅㅎ" 를 출력하시오. (age2 활용) (조건문 만을 사용)
Solution)
<pre>
<code>public class CDMain1 {
	public static void main(String[] args) {
	        int age2 = 3;
		if (age2 > 1 && age2 < 5) {
			System.out.println("ㅎㅅㅎ");
		} 
	}
}</code>
</pre>
***
### if, else if, else( 여러 조건 중 하나만)
***
### Problem2) // 술집에서 입장   
<pre>
<code>// 1. 나이가 20살 이상이면 "어서오세요"   
// 2. 15 <= 나이 < 20 이면 "더 크면 오세요"   
// 3. 10 <= 나이 < 15 면 "나가"   
// 4. 나머지는 "귀엽네" </code>
</pre>  

Solution)
<pre>
<code>public class CDMain1 {
	public static void main(String[] args) {	
		int height = 120;
	
	if (height >= 150) {
		System.out.println("Welcome");
	}else if (130 <= height) {
		System.out.println("welcome Friend");
	}else if (100 <= height) {
		System.out.println("welcome Boy");
	}else {
		System.out.println("Get out");
	}
	}
}</code>
</pre>
***	
### if, else if (여러개 조건 중 하나만)  <- 4가 들어갈 경우 2의배수, 4의배수도 해당되기 때문에 생길 수 있는 오류에 대응해야함
***
### ex)      
<pre>
<code>// 1. 5배수 조건 "a 는 5의 배수" 출력   
// 2. 2배수 조건 "a 는 2의 배수" 출력   
// 3. 4배수 조건 "a 는 4의 배수" 출력   
// 나머지는 해당 없음</code>
</pre>  

Solution)
<pre>
<code>public class CDMain1 {
	public static void main(String[] args) {	
		int a =4;
	
	if (a % 5 == 0) {
			System.out.println(a + "는 5의 배수");
		}else if (a % 2 == 0) {
			System.out.println(a + "는 2의 배수");
		}else if (a % 4 == 0) {
			System.out.println(a + "는 4의 배수");
		}else {
			System.out.println("해당 없음");
		}
	}
}</code>
</pre>
***
	