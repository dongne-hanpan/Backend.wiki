![image](https://user-images.githubusercontent.com/86644517/188429613-a370ad6e-fd51-4532-b8d0-67554a549e49.png)

처음보는 에러가 발생했다. The dependencies of some of the beans in the application context form a cycle

찾아보니 둘 이상의 Bean이 생성자를 통해 서로를 주입하려고할 때 발생하는 에러라고 한다.

이 경우 BowlingService와 MatchService가 서로의 생성자를 RequiredArgsConstructor 어노테이션을 통해 주입받아 발생하는 에러인듯하여 

MatchService에 있는 BowlingService 주입을 막아 보았다.

![image](https://user-images.githubusercontent.com/86644517/188430485-dc2c3a47-3164-46ad-822f-7dafc494b71f.png)

BowlingService에 있는 메서드를 MatchService에서 사용하기 위해 주입했던것이기에 동일한 기능을 하는 메서드를 MatchService에 작성해주고 다시 실행해보았다.  

![image](https://user-images.githubusercontent.com/86644517/188431048-5e0b4aa1-a878-4fde-90f5-77bfb6b77cbf.png)

UserService에서도 동일한 문제 발생. 마찬가지로 생성자 주입을 막고 메서드를 새로 작성하여 실행시켰다. 

![image](https://user-images.githubusercontent.com/86644517/188431432-d6ab7bde-88fa-4b87-9f4d-22d8cca3486c.png)

정상동작하는것을 확인

