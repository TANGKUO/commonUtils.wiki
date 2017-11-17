package com.tk.transaction.domain;

import java.io.Serializable;

import org.apache.commons.lang3.builder.ReflectionToStringBuilder;
import org.apache.commons.lang3.builder.ToStringStyle;

public abstract class BaseObject implements Serializable{
	
	

	public String toString(){
		return ReflectionToStringBuilder.toString(this,ToStringStyle.MULTI_LINE_STYLE);
	}
	

public String toString() {
		 ReflectionToStringBuilder builder = new ReflectionToStringBuilder(this,ToStringStyle.MULTI_LINE_STYLE) {
	            @Override
	            protected boolean accept(Field field) {
	                return  !field.getName().equals("bankAccNo")  		&&
	                		!field.getName().equals("name") 	  		&&
	                		!field.getName().equals("mobile") 	  		&&
							!field.getName().equals("certificateCode") 	&&
							!field.getName().equals("sign");
	            }
	        };
	        return builder.toString();
		
	}

}
