设置超时
1.设置连接请求超时时间，如果连接无响应，则抛出超时异常
2.设置读操作超时时长，如过读取数据流时间超时，则抛出异常

Socket socket = new Socket();
socket.connect(new InetSocketAddress(ipAddress, port), 1000);//设置连接请求超时时间10 s
socket.setSoTimeout(30000);//设置读操作超时时间30 s

    1
    2
    3

注意：socket.setSoTimeout必须在connect之后设置，不然将不会生效。读操作将永远不会超时。


/**
	 * 设置连接请求超时时间10 s
	 */
	private static final int CONNECT_TIME_OUT = 10000;
	/**
	 * 设置读操作超时时间60s，单位为毫秒，默认1分钟
	 */
	private static final int READ_TIME_OUT = 60000;

public static Packets send2TcpServer(String serverIp, int iPort, String packetsRQ) throws HandlerException {
		Packets packetsRP = new Packets();

		boolean isOld = false;
		if (!packetsRQ.startsWith("A001")) {
			isOld = true;
		}

		OutputStream out = null;
		InputStream in = null;
		Socket socket = null;
		try {
			//socket = new Socket(serverIp, iPort);
			socket = new Socket();
			socket.setSendBufferSize(4096);
			socket.setTcpNoDelay(true);
			socket.connect(new InetSocketAddress(serverIp, iPort), CONNECT_TIME_OUT);
			socket.setSoTimeout(READ_TIME_OUT);
			socket.setKeepAlive(true);
			out = socket.getOutputStream();
			in = socket.getInputStream();
			out.write(packetsRQ.getBytes(CHARSET));
			out.flush();

			int headLen = HEAD_LEN_NEW;
			if (isOld) {
				headLen = HEAD_LEN_OLD;
			}

			// 读取报文头
			byte[] head = new byte[headLen];
			int headTotal = 0;
			int len = 0;
			while (headTotal < headLen && len > -1) {
				len = in.read(head, headTotal, headLen - headTotal);
				headTotal += len;
			}
			packetsRP.setHead(head);

			// 读取报文体
			int bodyLen = 0;
			if (isOld) {
				bodyLen = Integer.parseInt(new String(head));
			} else {
				bodyLen = Integer.parseInt(new String(head, 30, 10, CHARSET));
			}

			if (bodyLen > 0) {
				packetsRP.setLen(bodyLen);

				byte[] body = new byte[bodyLen];

				int bodyTotal = 0;
				len = 0;

				while (bodyTotal < bodyLen && len > -1) {
					len = in.read(body, bodyTotal, bodyLen - bodyTotal);
					bodyTotal += len;
				}
				packetsRP.setBody(body);
			}
		} catch (Exception ex) {
			// 运营管理异常平台-并触发微信推送
			/*TriggerWxAlertUtil.addMerchantErrorInfo(TransCode.TRANS_900006.getCode(), ex.getMessage(),
					TriggerWxAlertUtil.buildRetErrMsgResp(TransCode.TRANS_900006.getCode(), ex.getMessage(), "", ""),
					"com.sdj.jiajiepay.online.util.YQUtil", "send2TcpServer", "1",
					ErrorTypeCode.ERRORTYPE_OPERATOR.getCode());*/
			logger.error(ex.getMessage(), ex);
			throw new HandlerException(TransCode.TRANS_900006.getCode(), "请求银行异常");
		} finally {
			try {
				if (out != null) {
					out.close();
				}
				if (in != null) {
					in.close();
				}
				if (socket != null) {
					socket.close();
				}
			} catch (Exception e1) {
				// e1.printStackTrace();
				logger.error(e1.getMessage(), e1);
			}
		}

		return packetsRP;
	}