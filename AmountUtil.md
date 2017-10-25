package com.sdj.jiajiepay.online.util;

import java.math.BigDecimal;

public class AmountUtil {
	
	/**
     * 元转化为分
     * 
     * @param yuan
     * @return
     * @throws Exception
     */
    public static long yuan2Fen(String yuan)
    {
        BigDecimal bgdAmount = new BigDecimal(yuan);
        BigDecimal bgdTemp = new BigDecimal("100.00");
        return bgdAmount.multiply(bgdTemp).longValue();
    }
    
    /**
     * 转化单位分为元
     * 
     * @param lfen
     * @return
     */
    public static String fen2Yuan(long lfen)
    {
        long lyuan = lfen / 100;
        long lxiaoshu = lfen % 100;
        if (lxiaoshu < 10)
        {
            return lyuan + ".0" + lxiaoshu;
        }
        else
        {
            return lyuan + "." + lxiaoshu;
        }
    }
}


package com.sdj.jiajiepay.online.util;

import java.math.BigDecimal;
import java.math.BigInteger;
import java.math.RoundingMode;

import org.apache.commons.lang.StringUtils;

/**
 * 
 * Calculator
 * 
 * 2017年7月18日 上午9:22:57
 * 
 * @version 1.0.0
 *
 */
public class Calculator {
	/**
	 * 进行加法运算
	 * 
	 * @param d1
	 * @param d2
	 * @return
	 */
	public static double add(double d1, double d2) {
		BigDecimal b1 = new BigDecimal(d1);
		BigDecimal b2 = new BigDecimal(d2);
		return b1.add(b2).doubleValue();
	}

	/**
	 * 方法说明：加法运算
	 * 
	 * @param x
	 * @param y
	 * @return
	 */
	public static long addLong(long x, long y) {
		BigInteger bigX = new BigInteger(String.valueOf(x));
		BigInteger bigY = new BigInteger(String.valueOf(y));
		return bigX.add(bigY).longValue();
	}

	/**
	 * 进行减法运算
	 * 
	 * @param d1
	 * @param d2
	 * @return
	 */
	public static double sub(double d1, double d2) {
		BigDecimal b1 = new BigDecimal(d1);
		BigDecimal b2 = new BigDecimal(d2);
		return b1.subtract(b2).doubleValue();
	}

	/**
	 * 进行乘法运算
	 * 
	 * @param d1
	 * @param d2
	 * @return
	 */
	public static double mul(double d1, double d2) {
		BigDecimal b1 = new BigDecimal(d1);
		BigDecimal b2 = new BigDecimal(d2);
		return b1.multiply(b2).doubleValue();
	}

	/**
	 * 进行除法运算
	 * 
	 * @param d1
	 * @param d2
	 * @param len
	 * @return
	 */
	public static double div(double d1, double d2, int len) {
		BigDecimal b1 = new BigDecimal(d1);
		BigDecimal b2 = new BigDecimal(d2);
		return b1.divide(b2, len, BigDecimal.ROUND_HALF_UP).doubleValue();
	}

	/**
	 * 进行四舍五入操作
	 * 
	 * @param d
	 * @param len
	 * @return
	 */
	public static double round(double d, int len) {
		BigDecimal b1 = new BigDecimal(d);
		BigDecimal b2 = new BigDecimal(1);
		// 任何一个数字除以1都是原数字
		// ROUND_HALF_UP是BigDecimal的一个常量，表示进行四舍五入的操作
		return b1.divide(b2, len, BigDecimal.ROUND_HALF_UP).doubleValue();
	}

	/**
	 * 方法说明：金额元转为分<br>
	 * 
	 * @param amount
	 * @return
	 */
	public static long jmoney(String amount) {
		if (StringUtils.isEmpty(amount)) {
			return 0;
		}
		if (amount.indexOf(",") != -1) {
			amount = amount.replace(",", "");
		}
		BigDecimal decimal = new BigDecimal(amount);
		return decimal.multiply(new BigDecimal(100))
				.setScale(0, BigDecimal.ROUND_HALF_EVEN).longValue();
	}

	/**
	 * 方法说明：金额元转为分<br>
	 * 
	 * @param amount
	 * @return
	 */
	public static long jmoney(double amount) {
		if (amount <= 0) {
			return 0;
		}
		BigDecimal decimal = new BigDecimal(amount);
		return decimal.multiply(new BigDecimal(100))
				.setScale(0, BigDecimal.ROUND_HALF_EVEN).longValue();
	}

	/**
	 * 方法说明：金额分转为元 除法运算(两位小数，四舍五入)
	 * 
	 * @param amount
	 *            金额（单位为分）
	 * @param n
	 *            小数点位数
	 * @return
	 */
	public static String fmoney(long amount, int n) {
		BigDecimal decimal = new BigDecimal(amount);
		return String.valueOf(decimal.divide(new BigDecimal(100), n,
				RoundingMode.HALF_UP));
	}

	/**
	 * 方法说明：金额分转为元, 2小数点位数 除法运算(两位小数，四舍五入)
	 * 
	 * @param amount
	 *            金额（单位为分）
	 * @return
	 */
	public static double fmoney(long amount) {
		if (amount <= 0) {
			return 0D;
		}
		BigDecimal decimal = new BigDecimal(amount);
		return decimal.divide(new BigDecimal(100), 2, RoundingMode.HALF_UP)
				.doubleValue();
	}

	/**
	 * 方法说明：金额分转为元 除法运算(两位小数，四舍五入)
	 * 
	 * @param amount
	 *            金额（单位为分）
	 * @param n
	 *            小数点位数
	 * @return
	 */
	public static String fmoney(String amount, int n) {
		if (StringUtils.isEmpty(amount)) {
			return "0.00";
		}
		BigDecimal decimal = new BigDecimal(amount);
		return String.valueOf(decimal.divide(new BigDecimal(100), n,
				RoundingMode.HALF_UP));
	}

	/**
	 * 方法说明：金额分转为万元 除法运算(两位小数，四舍五入)
	 * 
	 * @param amount
	 *            金额（单位为分）
	 * @param n
	 *            小数点位数
	 * @return
	 */
	public static String wmoney(String amount, int n) {
		if (StringUtils.isEmpty(amount)) {
			return "0.00";
		}
		BigDecimal decimal = new BigDecimal(amount);
		return String.valueOf(decimal.divide(new BigDecimal(1000000), n,
				RoundingMode.HALF_UP));
	}

	/**
	 * 方法说明：金额万元转为分 乘法运算
	 * 
	 * @param amount
	 *            金额（单位为万）
	 * @return
	 */
	public static long wmoney(String amount) {
		if (StringUtils.isEmpty(amount)) {
			return 0;
		}
		BigDecimal decimal = new BigDecimal(amount);
		return decimal.multiply(new BigDecimal(1000000))
				.setScale(0, BigDecimal.ROUND_HALF_EVEN).longValue();
	}

}

