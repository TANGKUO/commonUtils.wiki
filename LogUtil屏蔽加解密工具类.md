package com.sdj.jiajiepay.online.util;

import java.util.Map;

import org.apache.commons.lang.StringUtils;

import com.alibaba.fastjson.JSON;

/**
 * 
 * @ClassName: LogUtil
 * @Description: ()
 * @author
 * @date 2017年10月27日 下午2:12:38
 *
 */
public class LogUtil {

	/**
	 * 方法说明：<br>
	 * 屏蔽卡号打印
	 */
	public static String getCardLog(String cardNo) {
		if (null == cardNo || cardNo.length() == 0) {
			return "";
		}
		StringBuilder meta = new StringBuilder();
		int len = cardNo.length();
		if (len <= 4) {
			return "****";
		} else if (len > 4 && len <= 8) {
			return meta.append(cardNo.substring(0, len - 4)).append("****")
					.toString();
		} else {
			return meta.append(cardNo.substring(0, len - 8)).append("****")
					.append(cardNo.substring(len - 4)).toString();
		}
	}

	/**
	 * 格式化银行卡号,前六后四
	 * 
	 * @param cardNo
	 * @return
	 */
	public static String formatBankCardNo(String cardNo) {
		if (StringUtils.isEmpty(cardNo)) {
			return "";
		}
		if (cardNo.length() <= 10) {
			return cardNo;
		}
		StringBuffer sb = new StringBuffer();
		sb.append(cardNo.substring(0, 6)).append("****")
				.append(cardNo.substring(cardNo.length() - 4, cardNo.length()));
		return sb.toString();
	}

	/**
	 * 获取身份证前3后4位
	 * 
	 * @param idCard
	 * @return
	 */
	public static String getIdCardFirst3Last4(String idCard) {
		if (StringUtils.isEmpty(idCard)) {
			return "";
		}
		if (idCard.length() <= 10) {
			return idCard;
		}
		StringBuffer sb = new StringBuffer();
		sb.append(idCard.substring(0, 3)).append("****")
				.append(idCard.substring(idCard.length() - 4, idCard.length()));
		return sb.toString();
	}

	/**
	 * 获取银行卡前6后4位
	 * 
	 * @param idCard
	 * @return
	 */
	public static String getBankCardFirst6Last4(String bankCard) {
		if (StringUtils.isEmpty(bankCard)) {
			return "";
		}
		if (bankCard.length() <= 10) {
			return bankCard;
		}
		StringBuffer sb = new StringBuffer();
		sb.append(bankCard.substring(0, 6))
				.append("****")
				.append(bankCard.substring(bankCard.length() - 4,
						bankCard.length()));
		return sb.toString();
	}

	/**
	 * 隐藏真实姓名 姓
	 * 
	 * @param name
	 * @return
	 */
	public static String getName(String name) {
		if (StringUtils.isNotEmpty(name)) {
			if (name.length() > 2) {
				name = "*" + name.substring(name.length() - 2, name.length());
			} else {
				name = "*" + name.substring(name.length() - 1, name.length());
			}
			return name;
		}
		return "";
	}

	/**
	 * 根据身份证获取性别 0女、1男
	 * 
	 * @param idCard
	 * @return
	 */
	public static int getSex(String idCard) {
		int sex = 0;
		if (idCard.length() > 15) {
			sex = Integer.parseInt(String.valueOf(idCard.charAt(16)));
		} else {
			sex = Integer.parseInt(String.valueOf(idCard.charAt(14)));
		}
		if (sex % 2 == 0) {
			return 0;
		} else {
			return 1;
		}
	}

	/**
	 * 根据身份证号码获取出生年月日
	 * 
	 * @param idCard
	 * @return
	 */
	public static String getBirth(String idCard) {
		String birth = idCard.substring(6, 14);
		String year = birth.substring(0, 4);
		String month = birth.substring(4, 6);
		String day = birth.substring(6, 8);
		return year + "-" + month + "-" + day;
	}

	/**
	 * 格式化银行卡号,隐藏至后四
	 * 
	 * @param cardNo
	 * @return
	 */
	public static String formatBankCardNo1(String cardNo) {
		if (StringUtils.isEmpty(cardNo)) {
			return "";
		}
		StringBuffer sb = new StringBuffer();
		sb.append("**************").append(
				cardNo.substring(cardNo.length() - 4));
		return sb.toString();
	}

	/**
	 * 保留后四
	 * 
	 * @param cardNo
	 * @return
	 */
	public static String formatBankCardNo2(String cardNo) {
		if (StringUtils.isEmpty(cardNo)) {
			return "";
		}
		StringBuffer sb = new StringBuffer();
		sb.append(cardNo.substring(cardNo.length() - 4));
		return sb.toString();
	}

	/**
	 * 格式化手机号码
	 * 
	 * @param cardNo
	 * @return
	 */
	public static String formatMobile(String mobile) {
		if (StringUtils.isEmpty(mobile)) {
			return "";
		}
		if (mobile.length() <= 7) {
			return mobile;
		}
		StringBuffer sb = new StringBuffer();
		sb.append(mobile.substring(0, 3)).append("****")
				.append(mobile.substring(mobile.length() - 4, mobile.length()));
		return sb.toString();
	}

	/**
	 * 获取银行卡后四位
	 * 
	 * @param cardNo
	 * @return
	 */
	public static String getBankCardRight4(String cardNo) {
		if (StringUtils.isEmpty(cardNo)) {
			return "";
		}
		if (cardNo.length() <= 4) {
			return cardNo;
		}

		return cardNo.substring(cardNo.length() - 4, cardNo.length());
	}

	/**
	 * 
	 * @Title: getCvn2Right1
	 * @Description: TODO(这里用一句话描述这个方法的作用)
	 * @param cvn2
	 *            String
	 * @return String 返回类型
	 */
	public static String getCvn2Right1(String cvn2) {
		if (StringUtils.isEmpty(cvn2)) {
			return "";
		}
		if (cvn2.length() <= 1) {
			return cvn2;
		}

		return cvn2.substring(cvn2.length() - 1, cvn2.length());
	}

	/**
	 * 
	 * @Title: getValidDateRight1
	 * @Description: (这里用一句话描述这个方法的作用)
	 * @param validDate
	 *            String
	 * @return String 返回类型
	 */
	public static String getValidDateRight1(String validDate) {
		if (StringUtils.isEmpty(validDate)) {
			return "";
		}
		if (validDate.length() <= 1) {
			return validDate;
		}

		return validDate.substring(validDate.length() - 1, validDate.length());
	}

	/**
	 * 格式化中文：返回＊ 打头的字符串
	 * 
	 * @param value
	 * @return
	 */
	public static String formatChinaiese(String value) {
		if (StringUtils.isEmpty(value)) {
			return "*";
		}
		return "*" + value.substring(1, value.length());
	}

	public static boolean checkNum(String barcode) {
		if (null == barcode || barcode.length() != 19) {
			return false;
		}

		try {
			Long.parseLong(barcode);
		} catch (Exception e) {
			return false;
		}

		int checkNo = Integer.valueOf(String.valueOf(barcode.charAt(18)));
		int count = 0;
		for (int i = 0; i <= 17; i++) {
			int p = Integer
					.valueOf(String.valueOf(barcode.charAt(18 - (i + 1))))
					* (2 * i + 1);
			int q = p / 10;
			int r = p - q * 10;
			count += (q + r);
		}
		int value = (count / 10 + 1) * 10 - count;
		return checkNo == value % 10;
	}

	/**
	 * @param str
	 * @param logger2
	 * 
	 * @Title: printReqMsg
	 * @Description: (打印输出请求对象参数信息,同时敏感字段处理后输出日志)
	 * @param authSignReq
	 *            设定文件
	 * @return void 返回类型
	 * @throws
	 */
	public static Map<String, Object> printReqMsg(Object authSignReq) {
		// 返回屏蔽后的Map
		String reqJsonStr = JSON.toJSONString(authSignReq);
		// 第三种方式
		@SuppressWarnings("unchecked")
		Map<String, Object> map = JSON.parseObject(reqJsonStr, Map.class);
		// "这个是用JSON类,指定解析类型，来解析JSON字符串"
		for (Object obj : map.keySet()) {
			// System.out.println("key为：" + obj + "值为：" + mapType.get(obj));
			if ("phoneNo".equals(obj)) {
				String phoneNo = (String) map.get(obj);
				map.put("phoneNo", formatMobile(phoneNo));
			}
			if ("accNo".equals(obj)) {
				String accNo = (String) map.get(obj);
				map.put("accNo", getBankCardFirst6Last4(accNo));
			}
			if ("certNo".equals(obj)) {
				String certNo = (String) map.get(obj);
				map.put("certNo", getIdCardFirst3Last4(certNo));
			}
			if ("cvn2".equals(obj)) {
				String phoneNo = (String) map.get(obj);
				map.put("phoneNo", getCvn2Right1(phoneNo));
			}
			if ("validDate".equals(obj)) {
				String phoneNo = (String) map.get(obj);
				map.put("validDate", getValidDateRight1(phoneNo));
			}
		}
		return map;
	}
}
