package com.sdj.jiajiepay.online.util;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;
import java.io.InputStreamReader;
import java.util.Properties;


public class PropertiesUtil{

	private static Properties properties = new Properties();

	private static String propName = File.separator + "app.properties";

	/**
	 * 
	 * @Title: getPropertiesValue
	 * @Description: (从propFileName文件中获取key值为propertiesKey的value返回)
	 * @param propFileName
	 *            String
	 * @param propertiesKey
	 *            String
	 * @return String 返回类型
	 * @throws
	 */
	public static String getPropertiesValue(String propFileName,
			String propertiesKey) {
		ClassLoader cl = Thread.currentThread().getContextClassLoader();
		try {
			if (propFileName == null) {
				propFileName = propName;
			}

			InputStream config = cl.getResourceAsStream(propFileName);
			properties.load(new InputStreamReader(config, "UTF-8"));

			config.close();
			return properties.getProperty(propertiesKey);

		} catch (FileNotFoundException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
		} catch (Exception e) {
			e.printStackTrace();
		}
		return null;
	}

}
