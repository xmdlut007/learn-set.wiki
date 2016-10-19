1. 定时任务    
  Calendar calendar = Calendar.getInstance();
  calendar.set(Calendar.HOUR_OF_DAY, 8);
  calendar.set(Calendar.MINUTE, 0);
  calendar.set(Calendar.SECOND, 0);
  calendar.set(Calendar.MILLISECOND, 0);
  Timer timer = new Timer();
  timer.schedule(new xxx(), calendar.getTime(), 1000 * 60 * 60 * 24);

  xxx   extends TimerTask {}
2. spring 的定时任务 Quartz

3. TimeUnit
