----------------------------------------------------------------------------------------------
<pre><code>
public Customer login(String id,String pass){

		Customer customer=customers.get(id.toLowerCase());
		String customerId=customer.getId();
		String customerPW=customer.getPassword();
		if(id.equals(customerId) && pass.equals(customerPW))	//아이디/비번와 등록된 아이디/비번 비교		
			return(customers.get(id.toLowerCase()));
		else
			return null;
}
</code></pre>
####등록한 아이디와 비밀번호를 Map에 저장한 후 그 값을 가져와서 로그인한 정보와 같은지 비교 하는 부분이다.####
----------------------------------------------------------------------------------------------
다음은
<pre><code>
        String id=request.getParameter("customerId");
		String name=request.getParameter("name");
		String password=request.getParameter("password");
		String gender =request.getParameter("gender");
		String email=request.getParameter("email");

		CustomerService instance=(CustomerService) CustomerService.getInstance();
		
		Customer customer=new Customer(id,password,gender,name,email);
		instance.addCustomer(customer);
</code></pre>
####이 코드는 register.jsp에서 입력 받은 데이터들을 getParameter로 받아와서 Customer 객체로 묶어서 놓은 후 CustomerService에 addCustomer에 객체를 보낸다. 
----------------------------------------------------------------------------------------------
다음은
<pre><code>
private static final CustomerService instance= new CustomerService();
	
	private  CustomerService(){
		customers=new HashMap<String, Customer>();		
	}
	
	public static CustomerService getInstance(){
		return instance;
	}
</code></pre>
####싱글톤 패턴이다. 인스턴스가 사용될 때에 똑같은 인스턴스를 만들어 내는 것이 아니라, 동일 인스턴스를 사용하게끔 하는 것이다.

----------------------------------------------------------------------------------------------