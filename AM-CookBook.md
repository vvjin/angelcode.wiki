本文档用来记录angel maker 脚本语言的用法
# 基本标签

* <%=pm.name%>

* <%=StringUtil.toCamel(pm.name)%>

* <%=StringUtil.toCamel(pm.name)%>

* #{AdapterUtil.get_type("java",column["type"])} 

* #{StringUtil.to_camel_instance(column["name"])}

* #{StringUtil.to_camel(column["name"])}


***

# 循环标签 
* 函数循环
       
       <%=
       begin    
          pm.item_list.each(){
            |item|
            result=add_item_tag(pm,ref,item)
          }
       rescue=>ex    
       end
       result
       %>
* #{} 利用tag拼接脚本

       <%=
       result=''
    		index=0
    		item["columns"].each do
    			|column|
    			begin 
    			  index=index+1
    			  result= "#{result}  #{column["name"]} "
			rescue => err  		
			  p err
			end
    		end
    		result
       %>
