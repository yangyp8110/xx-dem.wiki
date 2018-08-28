## pom依赖
```xml
        <dependency>
            <groupId>org.apache.poi</groupId>
            <artifactId>poi-ooxml</artifactId>
            <version>3.15</version>
        </dependency>
        <dependency>
            <groupId>org.apache.poi</groupId>
            <artifactId>poi-ooxml-schemas</artifactId>
            <version>3.15</version>
        </dependency>
        <dependency>
            <groupId>org.apache.poi</groupId>
            <artifactId>poi</artifactId>
            <version>3.15</version>
        </dependency>

        <!--大量数据读取-->
        <dependency>
            <groupId>xerces</groupId>
            <artifactId>xercesImpl</artifactId>
            <version>2.11.0</version>
        </dependency>
```
## 读取/写入公用类
```java
    //2003- 版本的excel
    private final static String excel2003L ="xls";
    //2007+ 版本的excel
    private final static String excel2007U ="xlsx";
    private final static SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");
    /**
     * 生成excel文件
     * @param fileFullName 保存文件的地址（eg C:\Users\用户名\Desktop\data.xls）
     * @param titles 文件头
     * @param values 需要写入的数据 Map<rowNo, <colNo, String>>
     * @return
     * @throws IOException
     */
    public static void saveExcel(String fileFullName, List<String> titles, Map<Integer, Map<Integer, String>> values) throws IOException {
        @Cleanup
        Workbook workbook = generateWorkbook(StringUtils.getFilenameExtension(fileFullName), titles, values);
        File file = new File(fileFullName);
        @Cleanup
        FileOutputStream fileOutputStream = new FileOutputStream(file);
        workbook.write(fileOutputStream);
        fileOutputStream.flush();
    }

    /**
     * 指定header名和map格式数据，生成Workbook
     * @param fileExtension
     * @param titles
     * @param values
     * @return
     * @throws IOException
     */
    public static Workbook generateWorkbook(String fileExtension, List<String> titles, Map<Integer, Map<Integer, String>> values) throws IOException {
        Workbook  workbook = createWorkBook(fileExtension);
        // 生成一个sheet表格
        Sheet sheet = workbook.createSheet();
        // 设置表格默认列宽度为15个字节
        sheet.setDefaultColumnWidth((short) 15);
        // 创建标题行
        Row row = sheet.createRow(0);
        for (int i = 0; i < titles.size(); i++) {
            row.createCell(i).setCellValue(titles.get(i));
        }
        //标题行数
        int headRow = 1;
        //写入正文
        for (Integer key : values.keySet()) {
            row = sheet.createRow(headRow + key);
            Map<Integer, String> keySet = values.get(key);
            for (int j = 0; j < keySet.size(); j++) {
                Cell cell = row.createCell(j);
                cell.setCellValue(keySet.get(j));
            }
        }

        return workbook;
    }


    /**
     * 读取Excel为Json字符串，客户端反序列化即可得到List
     * @param inputStream
     * @param filenameExtension
     * @param headerMapper 【列序号】和【Json的Key名】组成Key-Value
     * @return
     * @throws Exception
     */
    public static String getJson(InputStream inputStream, String filenameExtension, Map<Integer, String> headerMapper) throws Exception {
        @Cleanup
        Workbook wb = createWorkBook(filenameExtension ,inputStream);

        Sheet sheetAt = wb.getSheetAt(0);
        int lastRowNum = sheetAt.getLastRowNum();

        StringBuilder sb = new StringBuilder();
        sb.append("[");
        for (int i = 0; i <= lastRowNum; i++) {
            Row row = sheetAt.getRow(i);
            if (i == 0) {
                continue;
            }
            sb.append("{");
            int physicalNumberOfCells = row.getPhysicalNumberOfCells();
            for (int j = 0; j < physicalNumberOfCells; j++) {
                Object value = getCellValue(row.getCell(j));
                sb.append("\"").append(headerMapper.get(j)).append("\":\"").append(value).append("\"");
                if (j < physicalNumberOfCells - 1) {
                    sb.append(",");
                }
            }
            sb.append("}");
            if (i < lastRowNum) {
                sb.append(",");
            }
        }
        sb.append("]");
        return sb.toString();
    }

    /**
     * 根据inputStream创建一个Workbook
     * 10W一下读取
     * @param fileType
     * @param inputStream
     * @return
     * @throws Exception
     */
    private static Workbook createWorkBook(String fileType, InputStream inputStream) throws Exception {
        Workbook wb;
        if (excel2003L.equals(fileType)) {
            //2003-
            wb = new HSSFWorkbook(inputStream);
        } else if (excel2007U.equals(fileType)) {
            //2007+
            wb = new XSSFWorkbook(inputStream);
        } else {
            throw new Exception("解析的文件格式有误！");
        }
        return wb;
    }

    /**
     * 创建一个Workbook
     * @param fileType
     * @return
     * @throws Exception
     */
    private static Workbook createWorkBook(String fileType) throws IOException {
        Workbook wb;
        if (excel2003L.equals(fileType)) {
            //2003-
            wb = new HSSFWorkbook();
        } else if (excel2007U.equals(fileType)) {
            //2007+  内存留存数据
            wb = new SXSSFWorkbook(10000);
        } else {
            throw new IOException("解析的文件格式有误！");
        }
        return wb;
    }

    /**
     * 读取Excel，返回Map
     * @param inputStream
     * @param filenameExtension
     * @param columnNos
     * @return
     * @throws Exception
     */
    public static Map<Integer,Map<Integer,Object>> getMapFromWorkBook(InputStream inputStream, String filenameExtension, List<Integer> columnNos) throws Exception {
        //Map<rowNo, Map<columnNo, columnValue>>
        Map<Integer, Map<Integer, Object>> sheetMap = new HashMap<>();

        @Cleanup
        Workbook wb = createWorkBook(filenameExtension ,inputStream);
        Sheet sheetAt = wb.getSheetAt(0);
        int lastRowNum = sheetAt.getLastRowNum();
        for (int i = 0; i <= lastRowNum; i++) {
            Row row = sheetAt.getRow(i);
            if(i == 0) {
                //skip header
                continue;
            }

            Map<Integer, Object> columnValMap = new HashMap<>();
            //按列展开
            for (Integer index : columnNos) {
                Object value = getCellValue(row.getCell(index));
                columnValMap.put(index, value);
            }

            sheetMap.put(i,columnValMap);
        }
        return sheetMap;
    }

    /**
     * 获取cell值
     * @param cell
     * @return
     */
    public static Object getCellValue(Cell cell) {
        Object value = "";
        switch (cell.getCellType()) {
            case Cell.CELL_TYPE_BLANK:
                value = "";
                break;
            case Cell.CELL_TYPE_BOOLEAN:
                value = cell.getBooleanCellValue();
                break;
            case Cell.CELL_TYPE_ERROR:
            case Cell.CELL_TYPE_FORMULA:
                break;
            case Cell.CELL_TYPE_NUMERIC:
                if (HSSFDateUtil.isCellDateFormatted(cell)) {
                    value = sdf.format(HSSFDateUtil.getJavaDate(cell.getNumericCellValue()));
                    break;
                } else {
                    value = new DecimalFormat("0").format(cell.getNumericCellValue());
                }
                break;
            case Cell.CELL_TYPE_STRING:
                value = cell.getStringCellValue();
                break;
        }
        return value;
    }
}
```