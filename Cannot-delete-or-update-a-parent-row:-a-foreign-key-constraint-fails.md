Cannot delete or update a parent row: a foreign key constraint fails (`project`.`message`, CONSTRAINT `FK6knccnutt3aovs8ugaam7fhrl` FOREIGN KEY (`match_id`) REFERENCES `matches` (`match_id`))

match 테이블 데이터 삭제시 발생하는 에러.  

하나의 match에 여러개의 messge가 연결되어 있음 (OneToMany)

매치를 삭제하려고 하니 매치를 참조하고있는 메세지들이 삭제되지 않아 에러가 발생

해결 : 

자식객체를 먼저 삭제하고 부모객체를 삭제

![image](https://user-images.githubusercontent.com/86644517/191164598-6e94ca56-815b-41b6-bb1b-a29a746293b7.png)
