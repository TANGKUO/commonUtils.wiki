@Test
	public void testThreadPool() {

		// 采用新特性来启动和管理线程——内部使用线程池
		ExecutorService pool = Executors.newFixedThreadPool(1);
		// 模拟10个客户端访问
		for (int index = 0; index < 10; index++) {

			Callable<Object> rsp = new Callable<Object>() {
				@Override
				public Object call() throws Exception {
					long startTimes = System.currentTimeMillis();
					// 业务逻辑操作
					testOrderQuery();
					long endTimes = System.currentTimeMillis();

					return "返回用时: " + (endTimes - startTimes);
				}
			};

			Future<Object> f1 = pool.submit(rsp);
			try {
				System.out.println(">>>" + f1.get().toString());
			} catch (InterruptedException | ExecutionException e) {
				e.printStackTrace();
			}

			// 判断跳出循环机制，避免

			// 银联全渠道接口,请先将查询频率调低，别超过2s/笔 2017-10-10
			try {
				TimeUnit.SECONDS.sleep(0);
			} catch (InterruptedException e) {
				e.printStackTrace();
			}
		}

		// 关闭线程池
		pool.shutdown();
	}