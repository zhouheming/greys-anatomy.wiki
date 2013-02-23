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


 - 练习
    使用greys监控上面代码中executePlus和executeSub两个方法的执行次数，10秒钟为间隔。
    
    example:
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
