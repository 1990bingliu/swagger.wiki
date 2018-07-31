# 引用类的json数据格式
```
     *     @SWG\Parameter(
     *         name="body",
     *         in="body",
     *         description="some massage",
     *         required=true,
     *         @SWG\Schema(ref="#/definitions/AccountClass"),
     *     ),
```
# 引用类数组的json数据格式
```
     *     @SWG\Parameter(
     *         name="body",
     *         in="body",
     *         description="some massage2",
     *         required=true,
     *         @SWG\Schema(
     *              type="array",
     *              @SWG\Items(ref="#/definitions/AccountClass2"),
     *         )
     *     ),
```
