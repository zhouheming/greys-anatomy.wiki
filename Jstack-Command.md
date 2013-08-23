- 本节为您介绍Jstack命令的基本使用方法.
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
    (如果你已看过其他命令的介绍并且了解了我们样例代码的内容，那么这个样例代码不用细看了，他们一同一个^_^)简单的阅读这个样例代码之后，逻辑很简单，即无限循环随机对count值进行加减。依靠这个样例代码我们就可以开始学习greys使用了。

 - jstack命令

    1.很多时候我们都知道一个方法被执行，但这个方法被执行的路径非常多。或者你根本就不知道这个方法是从那里被执行了，正在郁闷，正在彷徨。此时你需要的是jstack命令。
```
ga?>jstack -class .*CalculateData -method getCount
---------------------------------------------------------------
done. probe:c-Cnt=1,m-Cnt=1

Thread Info:main
    at GreysCase$CalculateData.getCount(GreysCase.java:-1)
    at GreysCase.executePlus(GreysCase.java:8)
    at GreysCase.main(GreysCase.java:54)
```
这样，我们看到了每次执行getCount方法的调用堆栈。