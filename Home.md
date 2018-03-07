Welcome to the SWtest wiki!

bool is_alpha(string s) {
	char c;
	bool flag;

	for (int i = 0; i < s.length(); i++) {
		c = s.at(i);
		if (!((c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || (c == ' '))) {
			flag = false;
			break;
		}
		else
			flag = true;
	}
	return flag;
}
bool is_digit(string s) {
	int num;
	bool flag;

	try {
		num = stoi(s);
		flag = true;
	}
	catch (exception e) {
		flag = false;
	}
	return flag;

}