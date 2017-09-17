本文档用来记录angel maker 脚本语言的用法
# 基本标签
`
<%=pm.name%>

<%=StringUtil.toCamel(pm.name)%>

<%=StringUtil.toCamel(pm.name)%>
`

***

# 循环标签 
* 
    <%=
       result=""
       begin    
          pm.item_list.each(){
            |item|
            result=add_item_tag(pm,ref,item)
          }
       rescue=>ex    
       end
       result
    %>
* 
	<%=
    		result=''
    		index=0
    		item["columns"].each do
    			|column|
    			begin 
    			index=index+1
    			result= result + "    
    @Test
    public void #{column["name"]}_Test_#{index}() {
    	
    }
    		"
				rescue => err  
					puts "error found in Test script."
					p err
				end
    		end
    		result
    %>`
`