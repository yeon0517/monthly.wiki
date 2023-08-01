## 📌 브랜드 All, List페이지

***

### ✔️ 브랜드 All 
● 모든 등록된 브랜드를 보여줌 <br/>
● 브랜드는 판매자 1인당 1개의 브랜드만 만들 수 있다<br/>
● 브랜드 클릭 시 해당 브랜드의 상세 페이지로 이동<br/>

### 💻 code

<details>
  <summary>Brand Serevice </summary>
 <div markdown="">

````java
public class BoardService {
    private final BoardMapper boardMapper;

    public List<BrandFileVo> selectAllBrands() {
        return boardMapper.selectAllBrands();
    }
````
</div>
</details>


<details>
  <summary>BrandController</summary>
 <div markdown="">

````java

    @GetMapping("/brand")
    public String brand(Model model) {
        List<BrandFileVo> brands = boardService.selectAllBrands();
        model.addAttribute("selectAllBrands", brands);
        return "board/board_brand";
    }

````
</div>
</details>

<details>
  <summary>BrandMapper.xml</summary>
 <div markdown="">

````java
    <select id="selectAllBrands" resultType="brandFileVo">
        SELECT MB.BRAND_NAME, MB.BRAND_CONTENTS,MBF.BRAND_NUMBER, MBF.BRAND_FILE_UPLOAD_PATH, MBF.BRAND_FILE_UUID, MBF.BRAND_FILE_NAME, MP2.PRODUCT_NUMBER
        FROM MONTHLY_BRAND MB
                 JOIN MONTHLY_BRAND_FILE MBF ON MB.BRAND_NUMBER = MBF.BRAND_NUMBER
                 JOIN MONTHLY_SELLER MS ON MB.SELLER_NUMBER = MS.SELLER_NUMBER
                 JOIN (
            SELECT MP1.BRAND_NUMBER, MAX(MP1.PRODUCT_REGISTER_DATE) AS MAX_PRODUCT_REGISTER_DATE
            FROM MONTHLY_PRODUCT MP1
            GROUP BY MP1.BRAND_NUMBER
        ) MP ON MB.BRAND_NUMBER = MP.BRAND_NUMBER
                 JOIN MONTHLY_PRODUCT MP2 ON MP.BRAND_NUMBER = MP2.BRAND_NUMBER AND MP.MAX_PRODUCT_REGISTER_DATE = MP2.PRODUCT_REGISTER_DATE
        WHERE MBF.BRAND_FILE_SIZE LIKE '%square%'
          AND MS.SELLER_STATUS = 1
        ORDER BY MP2.PRODUCT_NUMBER DESC
    </select>

````
</div>
</details>


### 💻 View

<details>
  <summary>Brand</summary>
 <div markdown="">

![localhost_10000_board_brand](https://github.com/yeon0517/monthly/assets/112221690/9607f0cd-8e81-4504-8aa1-1a79ce1389cf)

</div>
</details>




***

### ✔️ 브랜드 상세페이지
● 브랜드의 제품들을 모두 보여줌

### 💻 code

<details>
  <summary>BrandDetailController</summary>
 <div markdown="">

````java
   @GetMapping("/brandDetail")
    public String brandDetail(Model model,Long brandNumber){
       List<ProductFileVo> productFileVo = boardService.brandDetail(brandNumber);
        model.addAttribute("brandDetail",productFileVo);
        model.addAttribute("productSelect" , boardService.productSelect());
        return "board/board_branddetail";
    }
````

</div>
</details>

<details>
  <summary>BrandDetailService</summary>
 <div markdown="">

````java
      public List<ProductFileVo> brandDetail(Long brandNumber) {
        return boardMapper.brandDetail(brandNumber);
    }
````

</div>
</details>


<details>
  <summary>BrandDetailMapper.xml</summary>
 <div markdown="">

````java
    <select id="brandDetail" resultType="productFileVo" parameterType="long">
        SELECT MB.BRAND_NAME, MB.BRAND_CONTENTS, MBF.BRAND_FILE_UPLOAD_PATH, MBF.BRAND_FILE_UUID, MBF.BRAND_FILE_NAME,MBF.BRAND_NUMBER
        FROM MONTHLY_BRAND MB
                 JOIN MONTHLY_BRAND_FILE MBF ON MB.BRAND_NUMBER = MBF.BRAND_NUMBER
        WHERE MBF.BRAND_FILE_SIZE LIKE '%long%'
          AND MB.BRAND_NUMBER =#{brandNumber}
    </select>

````

</div>
</details>

### 💻 View

<details>
  <summary>BrandDetail</summary>
 <div markdown="">

![localhost_10000_board_brandDetail_brandNumber=14](https://github.com/yeon0517/monthly/assets/112221690/2be959c4-7ed9-49d5-af6a-6a4798bbaaff)

</div>
</details>

