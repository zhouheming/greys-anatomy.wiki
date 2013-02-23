- 本节为您介绍Monitor命令的基本使用方法.
 - 样例代码
```
public class GreysCase {

	private int count;

	public void executePlus(CalculateData data) {
		count += data.getCount();
	}

	public void executeSub(CalculateData data) {
		count -= data.getCount();
	}

	public void setCount(int count) {
		this.count = count;
	}

	public int getCount() {
		return count;
	}
	
	/**
	 * 计算数据携带类
	 *
	 */
	public static class CalculateData{
		private int count;

		private CalculateData(int count) {
			this.count = count;
		}

		public int getCount() {
			return count;
		}

		public void setCount(int count) {
			this.count = count;
		}
		
	}
	
	public static void main(String... args) throws InterruptedException{
		GreysCase greysCase = new GreysCase();
		
		Random r = new Random();
		while(true){
			int rCount = r.nextInt(10);
			//随机执行plus和sub 方法
			if(r.nextInt(2) == 0){
				greysCase.executeSub(new CalculateData(rCount));
			}else{
				greysCase.executePlus(new CalculateData(rCount));
			}
			//每次计算完后随机休息一会，喝杯茶
			Thread.sleep(r.nextInt(1000));
		}
	}
}
```
    简单的阅读这个样例代码之后，逻辑很简单，即无限循环随机对count值进行加减。依靠这个样例代码我们就可以开始学习greys使用了。


 - monitor命令:

    1.使用greys监控上面代码中executePlus和executeSub两个方法的执行次数，10秒钟为间隔。
```
ga?>monitor -class .*GreysCase.* -method .*execute.* -cycle 10
---------------------------------------------------------------
done. probe:c-Cnt=2,m-Cnt=2

+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
|           timestamp |                                  class |    behavior | total | success | fail |   rt | fail-rate |
+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
| 2013-02-22 22:53:42 | com.googlecode.greys.example.GreysCase |  executeSub |    12 |      12 |    0 | 0.00 |     0.00% |
| 2013-02-22 22:53:42 | com.googlecode.greys.example.GreysCase | executePlus |     7 |       7 |    0 | 0.00 |     0.00% |
+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+

+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
|           timestamp |                                  class |    behavior | total | success | fail |   rt | fail-rate |
+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
| 2013-02-22 22:53:52 | com.googlecode.greys.example.GreysCase |  executeSub |     9 |       9 |    0 | 0.00 |     0.00% |
| 2013-02-22 22:53:52 | com.googlecode.greys.example.GreysCase | executePlus |    15 |      15 |    0 | 0.13 |     0.00% |
+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+

+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
|           timestamp |                                  class |    behavior | total | success | fail |   rt | fail-rate |
+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
| 2013-02-22 22:54:02 | com.googlecode.greys.example.GreysCase |  executeSub |    11 |      11 |    0 | 0.00 |     0.00% |
| 2013-02-22 22:54:02 | com.googlecode.greys.example.GreysCase | executePlus |    11 |      11 |    0 | 0.00 |     0.00% |
+---------------------+----------------------------------------+-------------+-------+---------+------+------+-----------+
```
通过简单的一行命令，我们就可以以10秒为周期监控java程序执行过程中每个方法的执行情况。 在这个例子中，我们也看到了executePlus和executeSub两个方法的执行次数及响应时间.

    2.上面例子看完后，我们会想，这个程序每次循环都需要创建CalculateData这个对象，那这个对象到底被创建了多少？他的性能怎么样？ 当然greys也可以监控对象的构造方法的相关情况。
```
ga?>monitor -class .*CalculateData.* -method <init> -cycle 10
---------------------------------------------------------------
done. probe:c-Cnt=1,m-Cnt=2

+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
|           timestamp |                                                class | behavior | total | success | fail |   rt | fail-rate |
+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
| 2013-02-22 23:00:34 | com.googlecode.greys.example.GreysCase$CalculateData |   <init> |    40 |      40 |    0 | 0.00 |     0.00% |
+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+

+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
|           timestamp |                                                class | behavior | total | success | fail |   rt | fail-rate |
+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
| 2013-02-22 23:00:44 | com.googlecode.greys.example.GreysCase$CalculateData |   <init> |    50 |      50 |    0 | 0.00 |     0.00% |
+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+

+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
|           timestamp |                                                class | behavior | total | success | fail |   rt | fail-rate |
+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
| 2013-02-22 23:00:54 | com.googlecode.greys.example.GreysCase$CalculateData |   <init> |    34 |      34 |    0 | 0.00 |     0.00% |
+---------------------+------------------------------------------------------+----------+-------+---------+------+------+-----------+
```
通过命令，我们看到了CalculateData这个对象每10秒钟被实例化的次数，每10秒次数都不同。

 - 其他样例 [monitor详细样例](https://github.com/chengtongda/greys-anatomy/wiki/Monitor-Command) [watch详细样例](https://github.com/chengtongda/greys-anatomy/wiki/Watch-Command)  [javascript详细样例](https://github.com/chengtongda/greys-anatomy/wiki/JavaScript-Command)