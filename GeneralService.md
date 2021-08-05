### GeneralService
a simple abstract implementation of Service that support CRUD operations, and which you can use in your application

#### method

BaseDTO< R > save(@NotNull S s)
> s is the Request view Model that you can save it in Data Base
>
> return the Response View Model that you must set in base class
>
> this method used for save in Data Base

BaseDTO< List< R > > saveAll(List< S > sList)
> sList is the list of Request view Model that you can save it in Data Base
>
> return the list of Response of view model
>
> this method used for save batch in Data base

BaseDTO< R > update(@NotNull S s, @NotNull I id)
> s  is the Request view Model that you can save it in Data Base
>
> id is the incrementalId of dataBase
>
> return the result of view Model
>
> this method used for update the Data

BaseDTO< Boolean > deleteById(@NotNull I id)
> id is the incrementalId of dataBase
>
> return the result such as true or false
>
> this methode used for delete Data with the incrementalId

BaseDTO<R> findById(@NotNull I id)

>id is the incrementalId of dataBase
>
> BaseDTO< R > is the result of find that you can give it the Response View Model
>
> this method used for fetch data from dataBase with the incrementalId of object

BaseDTO< Boolean > existsById(@NotNull I id)
> id is the incrementalId of dataBase
>
> return the result such as true or false
>
> used for to know that this incrementalId is in Data Base Or Not

BaseDTO< List< R > > getAll()
>return BaseDTO< List < R > > the list of response view model Data
>
> this method used for get all data from dataBse that you must know that the cost of this method is very expensive
you can choose the method findListByPagination(...) and findByPagination(..) for fetch by pagination

BaseDTO< PageDTO < List < R >>> findListByPagination(int page, int pageSize)
> page     is the number of page you need to fetch
>
> pageSize is the sizable page of data
>
> return BaseDTO<PageDTO < List < R>>> this methode return PageDTO that is all data in it


BaseDTO<PageDTO<List<R>>> findListByPagination(int page, int pageSize, String orders)
> page     is the number of page you need to fetch
>
> pageSize is the sizable page of data
>
> orders is the list of fields and your direction such as Asc and Desc
>
> return BaseDTO<PageDTO < List < R>>> this methode return PageDTO that is all data in it


BaseDTO<PageDTO<List<R>>> findByPagination(int page, int pageSize)
>page     is the number of page you need to fetch
>
> pageSize is the sizable page of data
>
> return BaseDTO<PageDTO < List < R>>> this methode return PageDTO that is all data in it
>
> this method call count method and return the count of data

BaseDTO<PageDTO<List<R>>> findByPagination(int page, int pageSize, String orders)
>
> page     is the number of page you need to fetch
>
> pageSize is the sizable page of data
>
> orders are the list of fields and your direction such as Asc and Desc
>
> return BaseDTO<PageDTO < List < R>>> this methode return PageDTO that is all data in it
>
> this method call count method and return the count of data

BaseDTO<Long> count()
>
> return the number of data
>
> this method used for count of data objects

### Example

~~~
@Service
public class AffairService extends GeneralService<Affair, AffairReqVM, AffairResVM, Long> {
}
~~~
