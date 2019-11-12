3. Class(Tính đóng gói Encapsulation in OOP)
* Định nghĩa lớp:Là một đơn vị bao gồm Thuộc tính (Properties) và Phương thức(method hay còn gọi là function) 
* Thuộc tính: được sử dụng để lưu trữ dữ liệu cho lớp. Cú pháp tương tự các biến và Hắng thông thường.
* Cú pháp truy cập: objectName->propertyName
`<php
<?php
class Human{
    public $name= 'ten';
    public function setName($newName){
        $this->name = $newName;
    }
}
$Danh= new Human();
echo $Danh->name; //ten
$Danh->setName('Danh');
echo $Danh->name; //Danh
?>
?>`

