/*jadclipse*/// Decompiled by Jad v1.5.8g. Copyright 2001 Pavel Kouznetsov.
// Jad home page: http://www.kpdus.com/jad.html
// Decompiler options: packimports(3) radix(10) lradix(10) 
// Source File Name:   HttpClientHelper.java

package com.mbfe.common.httpclient;

import java.io.*;
import java.net.URI;
import java.util.*;
import org.apache.http.*;
import org.apache.http.auth.AuthScope;
import org.apache.http.auth.UsernamePasswordCredentials;
import org.apache.http.client.ClientProtocolException;
import org.apache.http.client.CredentialsProvider;
import org.apache.http.client.config.RequestConfig;
import org.apache.http.client.entity.UrlEncodedFormEntity;
import org.apache.http.client.methods.*;
import org.apache.http.client.protocol.HttpClientContext;
import org.apache.http.client.utils.URIUtils;
import org.apache.http.entity.StringEntity;
import org.apache.http.impl.client.*;
import org.apache.http.message.BasicNameValuePair;
import org.apache.http.util.EntityUtils;

// Referenced classes of package com.mbfe.common.httpclient:
//            HttpclientException

public class HttpClientHelper
{

    private HttpClientHelper()
    {
    }

    public static HttpClientHelper instance()
    {
        return instance(defaultRequestConfig, MAX_PER_ROUT.intValue(), MAX_TOTOAL_CONN.intValue());
    }

    public static HttpClientHelper instance(RequestConfig reqConfig, int maxPerRout, int maxTotalConn)
    {
        if(helper == null)
            synchronized(com/mbfe/common/httpclient/HttpClientHelper)
            {
                if(helper == null)
                {
                    helper = new HttpClientHelper();
                    client = HttpClientBuilder.create().setDefaultRequestConfig(reqConfig).setMaxConnPerRoute(maxPerRout).setMaxConnTotal(maxTotalConn).build();
                }
            }
        return helper;
    }

    public String httpGet(String url)
        throws HttpclientException
    {
        HttpGet httpGet = new HttpGet(url);
        HttpResponse response = null;
        try
        {
            response = client.execute(httpGet);
        }
        catch(ClientProtocolException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_CLIENTPROTOCOL_ERROR);
        }
        catch(IOException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
        }
        int stateCode = response.getStatusLine().getStatusCode();
        if(HTTP_OK_CODE != stateCode)
            throw new HttpclientException(HttpclientException.RESP_HTPP_STATUS_NOTOK, (new StringBuilder("statuCode:")).append(stateCode).toString());
        HttpEntity entity = response.getEntity();
        try
        {
            return EntityUtils.toString(entity);
        }
        catch(ParseException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
        }
        catch(IOException e)
        {
            e.printStackTrace();
        }
        throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
    }

    private String basePost(String url, StringEntity reqEntity, String encode)
        throws HttpclientException
    {
        HttpResponse response = originalPost(url, reqEntity, encode);
        HttpEntity entity = response.getEntity();
        String responseStr = null;
        try
        {
            responseStr = EntityUtils.toString(entity);
        }
        catch(ParseException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
        }
        catch(IOException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
        }
        return responseStr;
    }

    public HttpResponse originalPost(String url, Map params, String encode)
        throws HttpclientException
    {
        UrlEncodedFormEntity uefEntity = null;
        if(params != null)
        {
            List formparams = new ArrayList();
            java.util.Map.Entry entry;
            for(Iterator iterator = params.entrySet().iterator(); iterator.hasNext(); formparams.add(new BasicNameValuePair((String)entry.getKey(), (String)entry.getValue())))
                entry = (java.util.Map.Entry)iterator.next();

            try
            {
                uefEntity = new UrlEncodedFormEntity(formparams, encode);
            }
            catch(UnsupportedEncodingException e)
            {
                e.printStackTrace();
                throw new HttpclientException(HttpclientException.UNSUPPORT_ENCODING);
            }
        }
        return originalPost(url, ((StringEntity) (uefEntity)), encode);
    }

    private HttpResponse originalPost(String url, StringEntity reqEntity, String encode)
        throws HttpclientException
    {
        HttpPost httpPost = new HttpPost(url);
        if(reqEntity != null)
            httpPost.setEntity(reqEntity);
        HttpResponse response = null;
        try
        {
            response = client.execute(httpPost);
        }
        catch(ClientProtocolException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_CLIENTPROTOCOL_ERROR);
        }
        catch(IOException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
        }
        int stateCode = response.getStatusLine().getStatusCode();
        if(HTTP_OK_CODE != stateCode)
            throw new HttpclientException(HttpclientException.RESP_HTPP_STATUS_NOTOK, (new StringBuilder("statuCode:")).append(stateCode).toString());
        else
            return response;
    }

    public String httpPost(String url, String paramKey, String paramValue)
        throws HttpclientException
    {
        Map params = new HashMap();
        params.put(paramKey, paramValue);
        return httpPost(url, params, ENCOCE_UTF_8);
    }

    public String httpPost(String url, Map params)
        throws HttpclientException
    {
        return httpPost(url, params, ENCOCE_UTF_8);
    }

    public String httpPost(String url, Map params, String encode)
        throws HttpclientException
    {
        UrlEncodedFormEntity uefEntity = null;
        if(params != null)
        {
            List formparams = new ArrayList();
            java.util.Map.Entry entry;
            for(Iterator iterator = params.entrySet().iterator(); iterator.hasNext(); formparams.add(new BasicNameValuePair((String)entry.getKey(), (String)entry.getValue())))
                entry = (java.util.Map.Entry)iterator.next();

            try
            {
                uefEntity = new UrlEncodedFormEntity(formparams, encode);
            }
            catch(UnsupportedEncodingException e)
            {
                e.printStackTrace();
                throw new HttpclientException(HttpclientException.UNSUPPORT_ENCODING);
            }
        }
        return basePost(url, uefEntity, encode);
    }

    public String httpPostUseJsonBody(String url, String jsonBody)
        throws HttpclientException
    {
        return httpPostUseJsonBody(url, jsonBody, ENCOCE_UTF_8);
    }

    private String httpPostUseJsonBody(String url, String jsonBody, String encode)
        throws HttpclientException
    {
        StringEntity jsonEntity = new StringEntity(jsonBody, encode);
        jsonEntity.setContentEncoding(encode);
        jsonEntity.setContentType("application/json");
        return basePost(url, jsonEntity, encode);
    }

    public String httpPostUseXmlBody(String url, String xmlBody)
        throws HttpclientException
    {
        return httpPostUseXmlBody(url, xmlBody, ENCOCE_UTF_8);
    }

    public String httpPostUseXmlBody(String url, String xmlBody, String encode)
        throws HttpclientException
    {
        StringEntity xmlEntity = new StringEntity(xmlBody, encode);
        xmlEntity.setContentType("text/xml;");
        return basePost(url, xmlEntity, encode);
    }

    public static HttpResponse httpDelete(String deleteUrl, String userName, String password)
        throws HttpclientException
    {
        URI uri = URI.create(deleteUrl);
        HttpHost host = URIUtils.extractHost(uri);
        UsernamePasswordCredentials creds = new UsernamePasswordCredentials(userName, password);
        CredentialsProvider credsProvider = new BasicCredentialsProvider();
        credsProvider.setCredentials(new AuthScope(host.getHostName(), host.getPort()), new UsernamePasswordCredentials(userName, password));
        HttpClientContext context = HttpClientContext.create();
        context.setCredentialsProvider(credsProvider);
        CloseableHttpClient client = HttpClientBuilder.create().build();
        HttpDelete httpDelete = new HttpDelete(deleteUrl);
        HttpResponse response;
        try
        {
            response = client.execute(httpDelete, context);
        }
        catch(ClientProtocolException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_CLIENTPROTOCOL_ERROR);
        }
        catch(IOException e)
        {
            e.printStackTrace();
            throw new HttpclientException(HttpclientException.RESP_IO_ERROR);
        }
        return response;
    }

    public static void main(String args[])
    {
        String fullurl = "http://127.0.0.1:8050/online-szpab-mbfe-P440300/szpabWap/payList";
        String paramStr = "{\"organize_code\":\"001522742505200\",\"request_id\":\"2016081014124536\",\"request_org_id\":\"2016081014124538\",\"version\":\"1.0.0\",\"query_time\":\"20160810141845\",\"sign\":\"uf+cC1g0+P36m/U5ECJYfZnkHJyp3XKDu8DwstWYls7gI1YNF355KqMVKPOpudJ+Se0sg22/2YAjOKbW9Iw+i6SCcAL5gHgoauk0ImKNt/mmH95pwGA2Z8wdHpeFQhxrUJmT98XZToSP04nCh/GKKAvgHmwX+mdvOAEZdRpeNnxtygu5T9dBLQ4Kp23TL40n3hmBqkqbeHkPVS8KJCeiryGVfViPjCeOhk9JOkDRV99SmVR/6Ve0edyD9xHJp2GeADkhqVakRt6jefBU8UXC/EAxcjQoezX32ABWnVZoXVCF4YxTfAJ1/uHpBDMTsXwccWGz6Q0Jjfrq7RJth9UElA==\"}";
        Map param = null;
        try
        {
            String str = instance().httpGet("http://www.baidu.com");
            HttpResponse response = instance().originalPost(fullurl, param, "UTF-8");
            System.out.println((new StringBuilder("\u8FD4\u56DE\uFF1A")).append(str).toString());
            System.out.println(response);
        }
        catch(HttpclientException e)
        {
            e.printStackTrace();
        }
    }

    private static HttpClientHelper helper;
    private static CloseableHttpClient client = null;
    private static Integer MAX_PER_ROUT = Integer.valueOf(10);
    private static Integer MAX_TOTOAL_CONN = Integer.valueOf(100);
    private static Integer CONNECT_TIME_OUT;
    private static Integer CONNECT_REQUEST_TIME_OURT;
    private static Integer SOCKET_TIME_OUT;
    private static RequestConfig defaultRequestConfig;
    public static String ENCOCE_UTF_8 = "UTF-8";
    public static int HTTP_OK_CODE = 200;

    static 
    {
        CONNECT_TIME_OUT = Integer.valueOf(10000);
        CONNECT_REQUEST_TIME_OURT = Integer.valueOf(10000);
        SOCKET_TIME_OUT = Integer.valueOf(60000);
        defaultRequestConfig = RequestConfig.custom().setSocketTimeout(SOCKET_TIME_OUT.intValue()).setConnectTimeout(CONNECT_TIME_OUT.intValue()).setConnectionRequestTimeout(CONNECT_REQUEST_TIME_OURT.intValue()).build();
    }
}


/*
	DECOMPILATION REPORT

	Decompiled from: D:\work\maven-repository\com\sdj\CommonUtil\2.1.14\CommonUtil-2.1.14.jar
	Total time: 38 ms
	Jad reported messages/errors:
Overlapped try statements detected. Not all exception handlers will be resolved in the method instance
	Exit status: 0
	Caught exceptions:
*/





/*jadclipse*/// Decompiled by Jad v1.5.8g. Copyright 2001 Pavel Kouznetsov.
// Jad home page: http://www.kpdus.com/jad.html
// Decompiler options: packimports(3) radix(10) lradix(10) 
// Source File Name:   HttpclientException.java

package com.mbfe.common.httpclient;

import com.pay.common.exception.CheckException;

public class HttpclientException extends CheckException
{

    public HttpclientException(String excepInfo[])
    {
        super(excepInfo);
    }

    public HttpclientException(String excepInfo[], String extInfo)
    {
        super(excepInfo, extInfo);
    }

    public static String SYS_PRE;
    public static String RESP_NETWORK_ERROR[];
    public static String RESP_IO_ERROR[];
    public static String RESP_CLIENTPROTOCOL_ERROR[];
    public static String UNSUPPORT_ENCODING[];
    public static String RESP_HTPP_STATUS_NOTOK[];

    static 
    {
        SYS_PRE = "HC";
        RESP_NETWORK_ERROR = (new String[] {
            (new StringBuilder()).append(SYS_PRE).append("001").toString(), "http\u7F51\u7EDC\u5F02\u5E38!", (new StringBuilder()).append(TYPE_ERROR).append("").toString()
        });
        RESP_IO_ERROR = (new String[] {
            (new StringBuilder()).append(SYS_PRE).append("002").toString(), "http IO\u5F02\u5E38!", (new StringBuilder()).append(TYPE_ERROR).append("").toString()
        });
        RESP_CLIENTPROTOCOL_ERROR = (new String[] {
            (new StringBuilder()).append(SYS_PRE).append("003").toString(), "ClientProtocol\u5F02\u5E38!", (new StringBuilder()).append(TYPE_ERROR).append("").toString()
        });
        UNSUPPORT_ENCODING = (new String[] {
            (new StringBuilder()).append(SYS_PRE).append("004").toString(), "\u4E0D\u652F\u6301\u7684encoding!", (new StringBuilder()).append(TYPE_ERROR).append("").toString()
        });
        RESP_HTPP_STATUS_NOTOK = (new String[] {
            (new StringBuilder()).append(SYS_PRE).append("005").toString(), "\u8FD4\u56DE\u975E200\u72B6\u6001!", (new StringBuilder()).append(TYPE_ERROR).append("").toString()
        });
    }
}


/*
	DECOMPILATION REPORT

	Decompiled from: D:\work\maven-repository\com\sdj\CommonUtil\2.1.14\CommonUtil-2.1.14.jar
	Total time: 110 ms
	Jad reported messages/errors:
	Exit status: 0
	Caught exceptions:
*/


