package com.sdj.cmbc.xm.server.common;
import java.io.IOException;
import java.io.StringReader;
import java.io.StringWriter;
import java.io.Writer;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;

import org.apache.xml.serialize.OutputFormat;
import org.apache.xml.serialize.XMLSerializer;
import org.w3c.dom.Document;
import org.xml.sax.InputSource;
import org.xml.sax.SAXException;

public class XmlFormatter {
	public static String xmlFormatOut(String unformattedXml) {  
        try {  
            final Document document = parseXmlFile(unformattedXml);  
            OutputFormat format = new OutputFormat(document);  
            format.setLineWidth(65);  
            format.setIndenting(true);  
            format.setIndent(2);  
            Writer out = new StringWriter();  
            XMLSerializer serializer = new XMLSerializer(out, format);  
            serializer.serialize(document);  
            return out.toString();  
        } catch (IOException e) {  
            throw new RuntimeException(e);  
        }  
    }  
  
    private static Document parseXmlFile(String in) {  
        try {  
            DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();  
            DocumentBuilder db = dbf.newDocumentBuilder();  
            InputSource is = new InputSource(new StringReader(in));  
            return db.parse(is);  
        } catch (ParserConfigurationException e) {  
            throw new RuntimeException(e);  
        } catch (SAXException e) {  
            throw new RuntimeException(e);  
        } catch (IOException e) {  
            throw new RuntimeException(e);  
        }  
    }  
  
    public static void main(String[] args) throws Exception{  
    	//未格式化前的xml
        String s = "<?xml version=\"1.0\" encoding=\"UTF-8\"?><ipay><head><version>1.0.0</version><merchantId>I00013</merchantId><msgType>02</msgType><tranCode>IFP001</tranCode><reqMsgId>8818554379343370</reqMsgId><payMsgId>2015120100372133</payMsgId><reqDate>20151201183801</reqDate><respDate>20151201184115</respDate><respType>E</respType><respCode>300001</respCode><respMsg>绑卡（签约）失败</respMsg></head><body><bankCardNo>6217582000004169123</bankCardNo><userId>1397051715640</userId><bankCode>BOC</bankCode><bindId></bindId></body></ipay>";  
        System.out.println(xmlFormatOut(s));  
          
    }  
}
