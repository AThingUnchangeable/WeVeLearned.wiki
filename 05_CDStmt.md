# CDMain1
###  Conditional Stmt조건문 (if)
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