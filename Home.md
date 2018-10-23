random.nextInt(10)，任意取[0,10)之间整数，其中0可以取到，10取不到。

public static int getRandom(int min, int max){
    Random random = new Random();
    return random.nextInt(max) % (max - min + 1) + min;

}

原理:
要得到的随机数的范围是[12,20]，假设返回的伪随机数的范围是[0,N)，也即[0,N-1]；
对得到的这个数模9，于是计算得到的数的范围是[0,8]；
再把结果加12，范围就是[12,20]了。