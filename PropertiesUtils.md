package com.sdj.jiajiepay.online.util;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;
import java.util.Properties;


public class PropertiesUtils {

	private static Properties properties = new Properties();

	private static String propName = File.separator + "app.properties";

	public static String getPropertiesValue(String propFileName,
			String propertiesKey) {
		ClassLoader cl = Thread.currentThread().getContextClassLoader();
		try {
			if (propFileName == null) {
				propFileName = propName;
			}
			InputStream config = cl.getResourceAsStream(propFileName);
			properties.load(config);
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
