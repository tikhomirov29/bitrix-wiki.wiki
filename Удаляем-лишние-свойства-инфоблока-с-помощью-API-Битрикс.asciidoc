[source,php]
----
function removeProps($start,$end) {
    if (CModule::IncludeModule("iblock"))
    {
        for ($i=$start;$i<=$end;++$i)
        {
            CIBlockProperty::Delete($i);
        }
    }
}

//удалятся все свойства с ID от 1 до 100
removeProps(1,100);
----