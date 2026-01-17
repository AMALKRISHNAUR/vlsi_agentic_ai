import pytest
import yaml
from vlsi_agentic_ai.utilities.config_loader import load_config

@pytest.fixture
def create_yaml(tmp_path):
    def _create(content):
        yaml_file = tmp_path / "config.yaml"
        yaml_file.write_text(content)
        return yaml_file
    return _create

def test_load_config_success(create_yaml):
    content = """
    design_prompt: "Generate Verilog for {spec}"
    test_prompt: "Create testbench for module: {module_name}"
    """
    yaml_file = create_yaml(content)
    config = load_config(yaml_file)
    assert config == {
        "design_prompt": "Generate Verilog for {spec}",
        "test_prompt": "Create testbench for module: {module_name}"
    }

def test_load_config_file_not_found():
    with pytest.raises(FileNotFoundError):
        load_config("non_existent.yaml")

def test_load_config_invalid_yaml(create_yaml):
    invalid_content = "invalid: yaml: here"
    yaml_file = create_yaml(invalid_content)
    with pytest.raises(ValueError):
        load_config(yaml_file)
