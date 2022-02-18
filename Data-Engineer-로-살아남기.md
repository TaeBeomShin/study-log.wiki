백엔드 공부만 했던 내가, 데이터 엔지니어? 삐슝빠슝  

일 인분 하기위해 발버둥 쳐보자.

일단, 기술스택 같은 것 제쳐두고, DE가 무슨 일을 하는지 부터 알아보자..

## [DE가 하는 일](https://www.youtube.com/watch?v=73QC3qw5b2Y&list=PLNkCniHtd0PNM4NZ5etgYMw4ojid0Aa6i&index=1)
데이터 엔지니어가 하는 일을 구글에 쳐보면 설명이 나오긴 하는데, 뭔가 딱 와닿지 않았다.(강의 몇 개 들으면서도 이거다 하는 느낌의 정리는 없었던 것 같다)  
링크로 건 이 영상이 가장 와닿고, 일목요연하게 잘 설명한 듯하다,, 기획자나 마케터를 돕는 일이 가장 하기 싫은 일이라는 것도..  
정리해보자면 다음과 같다.  

1) Bringing new Data to Company(새로운 데이터를 회사 DB등에 수집)
2) Writing Data Feed Data Pipeline(1을 수행하기 위한 파이프라인 구성을 위한 코드를 작성하기)
3) Making Tables Easier to Query With Views(raw data를 쿼리로 보기 쉽게 작은 테이블로 바꾸는 일)
4) Mornitoring Jobs(1,3을 위해 구성한 것들이 잘 돌아가고 있는지 모니터링)
5) Helping Others(비개발직군들 등이 table을 잘 이용할 수 있도록 설명하고 돕기..)

추가로, 데이터 엔지니어가 하는 일들은 대부분 자동화가 10년내에 가능한 것이 많다고 생각한다.  
그래서 모든 개발자들이 마찬가지겠지만, 신기술을 계속해서 익히고 다음 커리어로 어떤 걸 해나갈지 고민하고 공부하는게 필요할 것 같다.  

## [가이드 라인](https://www.youtube.com/watch?v=i25ttd32-eo)

1. Learn Python
I recommend following the Python for Everybody specialization course on Coursera, which is one of the most popular courses there

2. Learn SQL
SQL is still the lingua franca of data. I recommend going with Learn SQL Basics for Data Science course, because it contains some chapters which are very releavant to data engineering in partcular, e.g. distributed computing with Spark
3. Learn Bash scripting/Linux
I wouldn't take a full course on it, but at least read a good article.
if you do prefer to take a course/guided project, I think this one is short and good

4. Learn how to develop on the cloud, e.g. on AWS
There are a few good courses around there, but I think the Coursera one is the most comprehensive

비전공자라 근-본이 부족해서 인지 shell scripting이 어렵게 느껴짐.
무지성 sudo만 쓰다가 권한 나눠져 있는 계정으로 첨 들어가서 chomod +x 명령어도 까먹음(실화임)  

사내강의도 나쁘지 않긴한데 실습 빌런이라 실습을 안하면 배운 것 같지 않은 그런 느낌이라.. 일단 shell script 책/강의 구매함